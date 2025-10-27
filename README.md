docker clean up c drive space
docker system df

docker system prune -a

wsl --list --verbose



how to create an image
docker build -t user_name/project_name .
docker system df
docker images

docker login
docker run -p 8888:5000 user_name/project_name # here 5000 is in the Dockerfile

docker tag sadmanulhouqe/demo sadmanulhoque/demo
docker push sadmanulhoque/demo
