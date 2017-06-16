Used the Ubuntu t2.micro quick start template on AWS (1GB Ram only).

SSH’ed in. 

Install ffmpeg:
 - try `sudo apt-get update && sudo apt-get install ffmpeg`. If you have trouble, check the link on the next line.
 - followed these instructions: https://trac.ffmpeg.org/wiki/CompilationGuide/Ubuntu

Install golang:
 - followed these instructions: https://github.com/golang/go/wiki/Ubuntu
 - set the GOROOT to /usr/lib/go since thats where they were installed.

Install Livepeer.
 - run `go get github.com/livepeer/go-livepeer/cmd/livepeer`

Ran into memory issues on a micro install compiling livepeer. Followed these instructions to add 1GB of swap space
https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04

```
ubuntu@ip-172-31-5-96:~/go/src/github.com/livepeer/go-livepeer$ sudo fallocate -l 1G /swapfile
ubuntu@ip-172-31-5-96:~/go/src/github.com/livepeer/go-livepeer$ sudo chmod 600 /swapfile
ubuntu@ip-172-31-5-96:~/go/src/github.com/livepeer/go-livepeer$ sudo mkswap /swapfile
ubuntu@ip-172-31-5-96:~/go/src/github.com/livepeer/go-livepeer$ sudo swapon /swapfile
ubuntu@ip-172-31-5-96:~/go/src/github.com/livepeer/go-livepeer$ echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```