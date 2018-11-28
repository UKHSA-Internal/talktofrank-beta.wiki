Goad is used for load and stress testing: https://github.com/goadapp/goad.

There is a `goad` user setup with IAM.

`AWS_PROFILE=goad goad -n 10000 -c 10 --region=eu-west-1 https://www.talktofrank.com`