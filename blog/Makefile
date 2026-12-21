IMAGE_NAME := blog
IMAGE_TAG := latest
USER := antoniomartinezfernandez
CONTAINER_NAME := blog-server
HOST_PORT := 8080

.DEFAULT_GOAL := build
.PHONY: build push run stop clean

## build: Build the Docker image
build:
	docker build -t ghcr.io/$(USER)/$(IMAGE_NAME):$(IMAGE_TAG) .

## push: Push docker image to ghcr
push:
	docker push ghcr.io/$(USER)/$(IMAGE_NAME):$(IMAGE_TAG)

## run: Run the container in the background on port $(HOST_PORT)
run: build
	docker run -d --rm --name $(CONTAINER_NAME) -p $(HOST_PORT):80 $(IMAGE_NAME):$(IMAGE_TAG)

## stop: Stop the running container
stop:
	docker stop $(CONTAINER_NAME)

## clean: Remove the Docker image
clean:
	docker rmi -f $(IMAGE_NAME):$(IMAGE_TAG)