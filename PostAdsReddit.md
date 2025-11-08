
# Posting Ads on Reddot

This project uses a Dockerized bot named **`reddit-bot`** for posting ads on Reddot.

---

## 🐳 1. Build from Scratch

Build and start the container using the provided `.env` file:

```bash
sudo docker build -t reddit-bot .
sudo docker run -d --name reddit-bot --env-file .env reddit-bot
```

---

## 🔁 2. Rebuild

Stop the existing container and run it again:

```bash
sudo docker stop reddit-bot
sudo docker build -t reddit-bot .
sudo docker run -d --env-file .env reddit-bot
```

> 💡 Tip: If you’ve changed the Dockerfile, run the **build** step again before starting the new container.

---

## 🗑️ 3. Remove Container

To stop and remove the container completely:

```bash
sudo docker stop reddit-bot
sudo docker rm reddit-bot
```

---

## 📜 4. View Logs

Check logs from the running container:

```bash
sudo docker logs reddit-bot
```

Add `-f` to follow logs in real time:
```bash   
sudo docker logs -f reddit-bot
```

---

## 5. Useful related commands

```bash
sudo docker build  --platform linux/amd64 -t 192.168.51.10:5002/reddit-bot:AMD .
sudo docker push 192.168.51.10:5002/reddit-bot:AMD

192.168.51.10:5002/reddit-bot:AMD
```

List all containers (including stopped ones):
```bash
sudo docker ps -a
```
## Reddit tricks

### Init reddit
- **Purpose:** Initializes the Reddit API client using PRAW (Python Reddit API Wrapper).

- **Reddit-specific actions**:
  - Uses credentials (client_id, client_secret, username, password, user_agent) from .env.
  - Returns a reddit object that lets the bot interact with Reddit (read posts, submit posts, manage flairs, etc.).
- **Output**: Prints logged-in username for verification.
```bash
def init_reddit():
    try:
        reddit = praw.Reddit(
            client_id       =os.getenv("CLIENT_ID"),
            client_secret   =os.getenv("CLIENT_SECRET"),
            username        =os.getenv("USER"),
            password        =os.getenv("PASSWORD"),
            user_agent      =os.getenv("USER_AGENT"),
        )
        print("✅ Reddit client initialized successfully.")
        print(f"Logged in as: {reddit.user.me()}")
        return reddit
    except Exception as e:
        print("❌ Failed to initialize Reddit client. Check your .env settings.")
        print(e)
        raise
```

### Submit text
- **Purpose**: Submits a text post to a subreddit.
- **Reddit-specific actions**:
    - Fetches the subreddit object: reddit.subreddit(subreddit_name).
    - Looks for post flairs and applies the appropriate flair if specified.
- **Submits the post**: subreddit.submit(title=title, selftext=body,   flair_id=flair_id).
- **Error handling**: Catches Reddit API errors, forbidden subreddit access, OAuth errors, and prints informative messages.
- **Updates** the post log after a successful post.
```bash 
subreddit_name = server["subreddit"]
title = server["title"]
body = dedent(server["body"])
flair_text = server.get("flair")

try:
    subreddit = reddit.subreddit(subreddit_name)
    flair_id = None

    if flair_text:
        for flair in subreddit.flair.link_templates:
            if flair["text"].lower() == flair_text.lower():
                flair_id = flair["id"]
                break

```


### Getting all flair of certain sub-reddit.
- **Accesses the subreddit’s** link (post) flair templates via PRAW.
- **Converts** them into a list for easier iteration.
- **Each flair** in the list is a dictionary with keys like "text" (flair name) and "id" (internal flair ID used when posting).
```bash
flairs = list(subreddit.flair.link_templates)

if not flairs:
    print(f"No post flairs found for r/{subreddit_name}.")
else:
    print(f"Available link flairs for r/{subreddit_name}:")
    for flair in flairs:
        print(f"Flair text: {flair['text']} | Flair ID: {flair['id']}")
```