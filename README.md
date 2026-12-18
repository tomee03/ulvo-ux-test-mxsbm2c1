# Minimal Ulvo Git example

The web service builds a small HTTP server from the Dockerfile and checks the home page on both replicas. The worker runs from an image and writes a heartbeat once a minute. Both services stay private. This example needs no credentials, persistent storage or public domain.

1. Fork the repository and create an empty Ulvo project with a single environment called `test`.
2. In your fork, set `project` in `ulvo.toml` to the exact name of that project. Commit the change to `main`.
3. Inside the project, open **Git → Connect a repository**. Enter the HTTPS address of your fork. Leave the token blank for a public repository and choose **Check access**.
4. Under **Advanced**, verify that the default branch goes to `test`. Leave automatic webhook creation off for this example. Choose **Connect** when ready to deploy the current commit.
5. Check **Recent pushes** and **Overview**. Change the version in `index.html` on `main` to try another rollout.

Only connect a repository whose writers you trust. Once connected, new commits on the mapped branch can deploy automatically.
