# Security Audit Report

## Dockerfile Issues

The first problem was that the Dockerfile used `FROM node:latest`. This is bad because latest doesnt tell you which version your actually using. If I build today and someone else builds tommorow, we might get completely different versions of node and the app might break. Also the full node image is huge and has tons of packages we dont need. Every extra package is extra attack surface for hackers. I fixed this by using `node:20.18.1-alpine3.21` which is a specific version and alpine is a minimal image so theres less stuff for attackers to exploit.

The second issue was `COPY . .` which just copies everything from the project folder into the container. This means your .git folder, .env files with secrets, node_modules, test files, everything gets dumped in. The .git folder alone has your entire commit history which could contain passwords that were commited before. To fix this I created a .dockerignore file that excludes .git, .env, node_modules, test files, markdown files and other stuff that has no business being in a production container.

Third was `RUN npm install`. The problem with npm install is that it reads package.json and can actually modify the package-lock.json. It resolves version ranges so you might get different dependency versions on diffrent builds. npm ci is better because it reads only from package-lock.json and installs exact versions. If the lockfile is out of sync it fails instead of silently changing things. More reproducible and more secure.

The ENV lines were hardcoding secrets directly in the Dockerfile. `ENV SECRET_KEY=s3cr3t_k3y_abc123` and `ENV DB_PASSWORD=admin123` are baked into the image layers permanently. Anyone who runs docker history or inspects the image can see these values. Even if you delete them in a later layer they still exist in earlier layers. The fix is to not put secrets in the Dockerfile at all. You pass them at runtime using docker run -e or use a secrets manager. Never bake secrets into the image.

Then there was `RUN apt-get update && apt-get install -y curl vim wget`. A production container does not need curl, vim or wget. If an attacker manages to get code execution inside your container these are the first tools they will use. Curl and wget let them download malware or send your data to external servers. Vim lets them edit config files. The less tools available inside the container the less useful it is to an attacker. I removed this line completely.

`EXPOSE 22` means SSH. You should never SSH into a container. Containers are supposed to be temporary and disposable. If you need to debug you use docker exec from the host machine. Having SSH means you need to manage keys and access and it creates a permanent entry point that goes against the whole container model. I removed this.

One issue that wasnt marked was that there was no USER directive. By default docker runs everything as root. So if someone exploits your node app they have root access inside the container. Combined with something like --privileged flag they could even escape the container and get root on the host machine. The official node images already come with a user called node so I added `USER node` before the CMD instruction. The install steps still run as root because they need write permissions, but the actual application runs as a regular user.

I also reordered the COPY instructions for better layer caching. Instead of copying everything and then running npm ci, I first copy only package.json and package-lock.json, run npm ci, and then copy the rest. This way if I only change my source code docker doesnt reinstall all the dependencies because the package files havent changed. Its not a security thing but it makes builds much faster.


## CI/CD Pipeline Issues

The biggest problem was hardcoded secrets right in the yaml file. `DOCKER_HUB_PASSWORD: "p@ssw0rd_docker_123"` and `AWS_SECRET_ACCESS_KEY: "wJalrXUtnFEMI/K7MDENG/bPxRfiCY"` were sitting there in plain text. This file gets commited to git so anyone with repo access can see these credentials. I removed these and used GitHub Actions Secrets instead, like `${{ secrets.DOCKER_HUB_PASSWORD }}`. These are encrypted and never show up in logs.

The checkout action was using `actions/checkout@v3`. The v3 is a mutable tag meaning someone could push different code to that tag. If the actions/checkout repo gets compromised an attacker could push malicious code and your pipeline would run it without knowing. The fix is to pin to a specific commit SHA like `actions/checkout@a5ac7e51b41094c92402da3b24376905380afc29`. A SHA cant be changed. I also put a comment next to it with the version number so its readable.

The docker image was tagged as `myapp:latest` which is the same problem we saw in the Dockerfile. If you deploy version 2 and it breaks you cant easily rollback because latest has been overwritten. I changed it to use the git commit SHA as the tag, `myapp:${{ github.sha }}`. Every build gets a unique tag tied to the exact code that produced it.

`StrictHostKeyChecking=no` in the SSH command is basically telling your machine to connect to whatever server answers without verifying its actually your server. An attacker who intercepts the connection through DNS poisoning or network compromise could pretend to be your production server. You would deploy your code and secrets to their machine. I replaced this with a proper setup where we load the known host key from a GitHub secret before connecting, so SSH can verify the servers identity.

The `--privileged` flag on docker run was giving the container full access to the host machines kernel. It can access host devices, modify the host filesystem, load kernel modules. A compromised container with --privileged basically means a compromised host. I removed it. If the app needs specific linux capabilities you can add only those with --cap-add instead of giving everything.

There were no resource limits on the docker run command. Without --memory and --cpus a misbehaving container or a denial of service attack could eat up all the host resources. I added `--memory=512m --cpus=1` to limit what the container can consume.

I also added SSH key setup steps before the deploy step. The private key comes from GitHub secrets and the known hosts file is populated from a secret too, so we get proper authentication and host verification without hardcoding anything.


## Trivy Vulnerability Scan

I added a Trivy scan step in the pipeline between the build step and the push step. The position matters because the whole point is to gate the pipeline. If you scan after pushing then youve already published a vulnerable image to Docker Hub where anyone could pull it. If you scan after deploying then its already running in production. By scanning before push, a vulnerable image never leaves your build environment.

The scan is configured to fail the pipeline if any CRITICAL severity CVEs are found using exit-code 1. It only checks for critical issues so lower severity stuff doesnt block deployments. The scan output goes to a file called trivy-report.txt which gets uploaded as a build artifact. The upload step uses `if: always()` so that the report gets uploaded even when the scan fails, that way you can actually read what vulnerabilites were found.


## Decision Questions

### Q1 Vulnerability Management

So the situation is your trivy scan found 3 critical CVEs in OpenSSL in your base image but you cant upgrade the image because it breaks a native module in your app. A native module is basically a npm package thats written in C/C++ not just javascript. When it gets compiled during npm install it links to specific versions of system libraries like OpenSSL. If you change the OpenSSL version the native module crashes because it was built expecting the old version.

The first thing I would do is check if the CVEs are actually exploitable in our case. Like does our app even use the specific OpenSSL functions that are vulnerable. If it doesnt the risk is lower even though the vulnerable code is technically present.

Then I would apply mitigations. Set up firewall rules or network policies so the container can only talk to the specific services it needs like the database. This way even if someone exploits the OpenSSL bug they cant reach the internet to download malware or steal data. The container is already running as non-root and without --privileged so thats already limiting the damage.

After that I would talk to my manager and explain the situation clearly. Here are the 3 CVEs, here is what they can do, heres why we cant patch right now because the native module breaks, heres what I have done to reduce the risk, and heres when I think we can fix it properly. I would also create a ticket with a hard deadline to fix the native module compatibility so it doesnt just get forgotten.

This is basically mitigate plus accept risk. You cant fix it right now, you cant block the release forever, so you reduce the risk as much as possible and track what remains.

### Q2 Container Security

If a collegue says --privileged is fine because the service is internal only, they are basically assuming the only threat is someone from the internet. But that ignores alot of real scenarios.

First thing is, what if one of your npm packages gets hijacked. This happens regularly. Malicious code runs inside your container. Normally the container sandbox limits what it can do. But with --privileged the malicious code can escape the container completley and take over the entire host machine plus every other container running on it.

Second, theres insider threats. A disgruntled employee or a compromised internal account could exploit the privileged container to access things they shouldnt be able to.

Third is lateral movement. An attacker compromises some other internal service first maybe through phishing or stolen credentials. Now they are "internal". They reach your privileged container and use it as a stepping stone to own the host.

The real point is that security works in layers. "Its internal" is one layer. Container isolation is another layer. --privileged removes an entire layer. If the internal only assumption ever breaks because of a firewall misconfiguration or a VPN compromise or a cloud security group mistake, you have nothing left. Its like saying we dont need locks on the safe because the building has a front door.

Remove --privileged. If the app needs specific capabilities, grant only those with --cap-add.

### Q3 Git History and Secrets

When the manager says we are clean now after removing the hardcoded secrets from the yaml file, thats not actually true. Git preserves every version of every file in its commit history. The old commits still have the secrets in plain text. Anyone who clones the repo or has already pulled it can go back through the commit history and find them.

The most important thing to do is rotate the credentials. That means generate new passwords and API keys and invalidate the old ones. The docker hub password, the AWS secret key, assume they are compromised and change them immediately. This is the only thing that actually neutralizes the threat because even if someone finds the old secrets in git history they dont work anymore.

After rotating you can scrub the git history using tools like BFG Repo Cleaner or git filter-branch to rewrite the commits and remove the secrets. Then force push. But this is secondary because if anyone already pulled the repo they still have the old history locally. Rotation matters more than scrubbing because you have to assume the secret has been seen. You cant unsee it. Scrubbing is like closing the barn door after the horse has already left. Rotation makes the stolen key useless.

You should also check if the repo was ever public, if anyone forked it, and if the secrets show up in any CI logs or docker image layers.

### Q4 Trade-off Reasoning

My teammate has a fair point. Commit SHAs look like random strings and you cant tell what version it is just by looking at it. Finding the new SHA every time you want to update is annoying.

The practical approach is to pin to the SHA but add a comment with the version number right next to it. Something like `actions/checkout@a5ac7e51b41094c92402da3b24376905380afc29 # v4.1.1`. This way you get the security of an immutable SHA but anyone reading the file can imediately see what version it corresponds to.

On top of that you set up Dependabot or Renovate Bot. These are automated tools that watch your pinned dependencies. When a new version of a github action comes out the bot automatically opens a pull request updating the SHA for you. So the teammate never has to manually hunt for SHAs. You just review the PR and merge.

So basically, pin to SHAs for security, automate updates with Dependabot for maintainability. You dont have to choose between security and convenience, you use tooling to get both.