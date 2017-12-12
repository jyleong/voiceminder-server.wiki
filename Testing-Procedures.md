### setup virtual env

source ~/Python_envs/voiceminder/bin/activate

source voiceminder.env

### setup tunnel
lt -s voiceminder -p 5000

### run server
python3 src/run.py

### run client
python3 echoapp_client.py
