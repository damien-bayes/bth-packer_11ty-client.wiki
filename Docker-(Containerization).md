# Docker (Containerization)

Docker plays an essential part on the Baythium Packer and if you are familiar with it you CAN use the following commands for getting the ball rolling.

###### Variant 1

```bash
# NOT RECOMMENDED: docker rm -f baythium-packer_client
sudo docker rm baythium-packer_client && sudo docker stop baythium-packer_client

# Build a new docker image using the Dockerfile
timestamp=$(date +%s)
version="1.0.15"

# Variant 1
sudo docker build . \
--file dockerfile \
--tag baythium-ecosystem/baythium-packer_client:$version-$timestamp

# Variant 2
sudo docker build . \
--file dockerfile.alternative \
--tag baythium-ecosystem/baythium-packer_client:$version-$timestamp

# List all images
sudo docker images
 
# Run an isolated container using the specified options
sudo docker run \
-d \
--name baythium-packer_client \
--expose 10033 \
--net baythium-network-1 \
-e "VIRTUAL_HOST=packer.baythium.com, packer.bayesianflow.space" \
--restart=on-failure:3 \
baythium-ecosystem/baythium-packer_client:$version-$timestamp
```