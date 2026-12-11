# voice commands for Ubuntu computer

## [setup bluetooth device](../bluetooth-keypad-gamepad/README.md)

## Record voice
> record voice from microphone during 3 sec and save to mp3
### installation
```sh
sudo apt install ffmpeg
sudo apt install audacity # for editing sounds https://mixkit.co/free-sound-effects/
```

```sh
# play beep 
ffplay -nodisp -autoexit /home/soft/beep.mp3

# record audio 
rm /home/soft/command.mp3; ffmpeg -f pulse -i default -t 3 /home/soft/command.mp3

# play beep 
ffplay -nodisp -autoexit /home/soft/beep.mp3

```

## Decode voice and run the logic 
### installation
```sh
x-www-browser https://github.com/cherkavi/python-utilities/tree/master/voice
```

### voice recognition
```sh
# decode text 
source /home/projects/github-mirror/python-utilities/voice/virtual-env/bin/activate
python /home/projects/github-mirror/python-utilities/voice/mp3-transcript.py /home/soft/command.mp3
```