## Objective
* **Main objective**- Learn how to create a Docker image and create a RNotebook that does certain tasks
### Smaller objectives
* Create a Docker image built from the course base docker image with DESeq2 and pheatmap libraries
* Create a container with the newly created Docker image and use it to create an RNotebook
* Create an RNotebook that 
    * Creates a 5 by 10 matrix of random integers.  The column names are cond1, cond2, cond3, cond4, cond5, ctrl1, ctrl2, 
      ctrl3, ctrl4, ctrl5.  The row names are gene1, gene2, gene3 ...
    * Computes the fold change for each gene. 
## Duration
* Estimated time: 1 hour
* Actual time: 
## Procedure
1. Review course Lecture 1 Docker slides on Docker basics.
2. Read through a [Docker Tutorial](https://docs.docker.com/get-started/02_our_app/) on how to create and build a container image.
3. Clone `Angela_Ng` repository onto my local computer to be able to commit my files.
4. Create a subdirectory for this homework assignment.
5. Create a Dockerfile with the FROM command to use the bcb420-base-image as the base for my image.  Use two RUN commands to add the DESeq2 and pheatmap package.  Two commands are needed since DESeq2 is from Bioconductor while pheatmap is from CRAN.
6. Open terminal and build the container image with the command: 
``` bash
docker build '/Users/angela/Documents/BCB420/bcb420_code/Angela_Ng/Docker_HW'
```
7. Run the new image with the command:
```bash
docker run -e PASSWORD=changeit \
  -v "$(pwd)":/home/rstudio/projects \
  -p 8787:8787 \
  sha256:cfe857f428c8b2d4b818d22d349bfa17f883fc4a0eabb
```
8. Rename the image with `docker tag sha256:cfe857f428c8b2d4b818d22d349bfa17f883fc4a0eabb bcb420/`
## Results
A new image was successfully created with the two R packages DESeq2 and pheatmap.  The new image was successfully built.  After running the build command the terminal showed the new image name as `sha256:cfe857f428c8b2d4b818d22d349bfa17f883fc4a0eabb`
## Conclusion
## Outlook
## Issues Encountered
I originally tried to build my container image similar to the command used to build the bcb420-base-image `docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 Docker_HW`.  It gave an error that the repository name must be lowercase.  I then changed it to `docker run -e PASSWORD=changeit -v "$(pwd)":/home/rstudio/projects -p 8787:8787 docker_hw`, but this still gave an error.  The error said that it wasn't able to find the image `docker_hw`.  This led me to think that images hosted on Dockerhub and locally use different build commands.
## Key Notes
* An image is a template that defines how a container will be realized
* A container is a runtime instance of a Docker image 
* To build a local Docker image do `docker build {path to directory with Docker image}`
Clone the repository onto my local machine and put the files in there so they can be committed to the remote once finished. \
In the Dockerfile to install CRAN packages and Bioconductor packages the RUN commands are in a different format. \
Remember to use '\' in the Dockerfile
## References
* https://docs.docker.com/get-started/02_our_app/