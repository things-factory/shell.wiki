```shell
#! /bin/bash
  
clear

echo ""
echo "###########################"
echo "## OPA APP Starting ##"
echo "###########################"
echo ""

APP_PATH="/home/ubuntu/opa-app"

echo "APP Path: $APP_PATH"

cd $APP_PATH
nohup yarn serve & > /dev/null #can use npm instead of yarn
```