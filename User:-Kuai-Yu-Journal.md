# Journal

## Set up Docker
### Objective
1. Download and install docker desktop and set up notebook using docker
**estimated duration**: 1hr **Took**: 1.5hr

### Procedure
1. Docker desktop is installed in windows
2. run 
```
docker run -e PASSWORD=changeit --rm \
  -v ${PWD}:/home/rstudio/projects -p 8787:8787 \
  risserlin/bcb420-base-image:winter2021
```
It turns out I have to remove `\` on each line to make this command works

3. localhost:8787 shows the rstudio
### Conclusion
Docker is successfully set up.

## Basic bioinfo review