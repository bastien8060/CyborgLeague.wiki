# Introduction
CyborgLeague runs in two parts: 
- An AI Server (Image Recognition)
- Client Program (Plays League)

Though you don't have to, having another program doing all the AI stuff will let you offload the intensive CPU work to another machine/PC if needed.

> It is recommended to run the AI server on a Linux/WSL2 Machine which sees a 200% performance increase.

# Dependencies
- Firstly, you will need to have Python3.7 or higher installed. (Can be found on the Microsoft Store or here on [www.python.org](https://www.python.org/downloads/))
- Lastly, you will need to install certain modules, which can be installed by running in a console/terminal:
```bash
pip install asyncio colorama mss numpy opencv_python pynput requests scikit-image pywin32 win32gui
```


# Installation
To install it:
```sh 
git clone https://github.com/bastien8060/CyborgLeague
```

To run the API server:
```sh
cd CyborgLeague/server
python unix.py #if you are running on WSL2/Linux
python windows.py #if you are running on plain windows.
```

To run the client service:
```sh
cd CyborgLeague/client
python client.py
```

