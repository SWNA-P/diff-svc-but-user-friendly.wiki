This isn’t done I’ll finish it in a sec 

## Hiiii! You’re probs here because Google Colab sucks ass and you wanna train overnight (which is a good idea)

Using this as a baseline until the training: https://docs.google.com/document/d/1hWBZ9Ax-jV6_XRigELr4rTDW_JCw1ylsVP-gbiTy-DI/edit

# Setup!

It's best to set up a Virtual environment for Python 3.8.10 or just have a clean install of Python 3.8.10. Get that [here](https://www.python.org/downloads/release/python-3810/)

Set python up (duh) and download this repo/ unzip (also duh) 
It’s gonna be a slightly hefty download since I included the checkpoint files for easy access

Open Command line from the Diff-SVC folder you just downloaded (by going into the search bar and typing CMD)

Once that’s open, Install torch by using PIP:

### CPU training 
`pip install torch torchvision torchaudio`

### If you want GPU (CUDA compatible) support 

`pip install torch torchvision torchaudio --extra-index-url https://download.pytorch.org/whl/cu117` 

You need to do this separate from the requirements.txt since installing it from there is broken at the moment…

Once that’s done, do:

`pip install -r requirements.txt`

(Honestly if you don’t want everything you can replace requirements.txt to requirements_short.txt, however you should probs install all of the things for training, just in case)
Not everything might install correctly, Ima fix webrtcvad to  webrtcvad-wheels and remove broken torch once I get back to my computer lmfao so you don’t have to

Now might be a good time to restart your computer, because if you don’t Scipy won’t work (which is one of the main dependencies) and you’ll struggle hours like me lmao

ONCE SCIPY IS BEING A PAIN IN THE ASS you can finally start pre-training!

(Whoever I put y-n put the name you want for your model (NO SPACES!! Spaces=broken)

Put your raw voice data (wav or ogg) into the data/raw/y-n/

Depending on how much data you have it’ll be better, but you’re gonna need to split the files if they’re too long (or big in size)

For time splitting, you can use batch music file splitter, I’ll link to it in a second 

## woo training!

Use TrainGPU.bat to use GPU

Use TrainCPU.bat to train with CPU 
(which is like, hella slow, but it gets the job done. My Nvidia 1050ti is too shit apparently lmaoo)

## Possible problems!

Problem: _ufuncs import error: 1% is not a valid win32 application

Solution: Restart your computer (annoying I know lmao). Scipy needs something that's being locked by windows. 

Problem: checkpoints\\config.json not found

solution: Honestly idk how this happens, but I think deleting everything python related, reinstalling it all, and trying again might work. I'm doing that rn at least...