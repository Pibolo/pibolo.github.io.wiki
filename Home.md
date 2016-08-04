## Install in local for dev - complete 

### Prerequisites

- git
- docker

```bash
git clone https://github.com/Pibolo/pibolo.github.io.git pibolo_cv
cd pibolo_cv
git checkout new_cv

docker pull  sraleik/mon_cv.git:latest

cd ~/Documents/code/pibolo_cv

docker run -d -p 3000:3000 -e ALLOW_OVERRIDE=true -v (pwd):/app -e MAILGUN_API_KEY=<key-BLABLA> -e MAIL_DOMAIN=<sandboxBLABLA.mailgun.org> -e MAIL_TO=jeremy.alluin@gmail.com -e GIT_COMMIT=dev --name mon_cv sraleik/mon_cv:latest
```

if MAILGUN_API_KEY and MAIL_DOMAIN are fill properly, mailgun will work.
