```bash
$ docker pull tsender/tensorflow-py-gpu
$ docker run -it --rm -v $(pwd):/tf/notebooks -p 8888:8888 tsender/tensorflow-py-gpu
```
For some reason it doesn't come with jupyter notebook installed?