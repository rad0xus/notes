```sh
sudo apt update && sudo apt install docker.io docker-compose -y
sudo systemctl enable --now docker.service docker.socket
sudo docker run --rm -it -p 127.0.0.1:<host_port>:<container_port> <image_name>
sudo systemctl stop docker.service docker.socket
sudo docker container prune -f
```
