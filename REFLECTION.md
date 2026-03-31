

  Based on my Claude Code session, here's what AI actually helped me with. Putting these in my own words:
                              
  1. AI explained what npm ci is vs npm install — I'd never heard of it                                    
  2. AI explained layer caching and why you split COPY into two steps
  3. AI explained what --privileged does, --cap-add, and why "internal only" isn't a valid security argument 
  4. AI explained what CVEs are, what OpenSSL is, what native modules are — all ELI5                       
  5. AI explained why StrictHostKeyChecking=no is dangerous and how to fix it with known hosts               
  6. AI explained how git history preserves secrets and why rotation matters more than scrubbing           
  7. AI explained the SHA pinning + Dependabot approach for the trade-off question
  8. AI explained where Trivy should go in the pipeline and why position matters
  9. AI caught my Dockerfile ordering mistakes (npm ci before COPY, USER in wrong place, chown before
  WORKDIR)

  What I figured out myself:
  - Spotted the hardcoded secrets
  - Knew node:latest was problematic
  - Knew production containers don't need curl/vim/wget
  - Knew containers shouldn't run as root
  - Chose alpine as the minimal image variant


  - I didn't know what npm ci was and AI explained it
  - I didn't know what CVEs, OpenSSL, or native modules were and I had to ELI5
  - I made ordering mistakes in the Dockerfile (npm ci before COPY) and AI caught them
  - I got the --privileged and git history questions wrong initially
  - I figured out the hardcoded secrets, the root user issue, and alpine image on my own
