# Introduction

This page describes how to use Google Colab with a runtime on the oan-data server. One advantage of this is that your runtime has access to the raw and reduced data.

# Initial Set-Up

You should only have to do this initial set-up once.

1. Log in to oan-data with ssh.
```
ssh oan-data
```

2. Create an environment:
```
mkdir colab
cd colab
python3 -m venv .venv
source .venv/bin/activate
```

3. Install Jupyter notebook and the Google HTTP-over-websocket extension
```
pip install notebook
pip install jupyter_http_over_ws
jupyter serverextension enable --py jupyter_http_over_ws
```

# Using the Runtime

## Run the server

1. In one terminal, log in to oan-data with ssh.
```
ssh oan-data
```

2. Start the jupyter notebook server:
```
cd colab
source .venv/bin/activate
jupyter notebook --NotebookApp.allow_origin='https://colab.research.google.com' 
```
Look in the output for a URL like this:
```
http://localhost:8888/?token=c3854b9a52c7f5390948cc74659c4ae2b84c0c0a7275581b
```
Here, the 8888 is the port number on which the server is running. This will often be 8888, but if someone else is running a server, it might be higher. You will need this URL for two reasons: to determine which port to forward from your personal computer to oan-data and to connect to the runtime from the Colab notebook.

## Forward a port and load packages

1. In another terminal, log into oan-data and forward the appropriate port:
```
ssh oan-data -L 8888:localhost:8888
```
If the server is running on a different port, use that instead of 8888 in this command.

2. Run:
```
cd colab
source .venv/bin/activate
```

3. In this terminal, you can add additional python packages with `pip`. For example, these are probably useful
```
pip install astropy
pip install mathplotlib
pip install scipy
```
You can install additional packages here. The runtime should pick them up automatically.

## Connect to the server from a Colab notebook.

1. Open a Colab notebook in Chrome. (Safari doesn’t work. Firefox might; I don’t know.)

2. Click on the “Connect” button in the upper right and select “Connect to a local runtime”. Paste the URL above and click on “Connect”.

You are now running a Google Colab notebook (i.e., stored in your Google Drive) with a runtime on oan-data (i.e., with access to the data files in /nas). You can verify this by running `!uname -n` in a cell; it should produce “oan-data”.

# See Also

* [Local Runtimes](https://research.google.com/colaboratory/local-runtimes.html) at Colaboratory
