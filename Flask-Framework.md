Refer http://flask.pocoo.org/

pip install Flask  
sudo chown -R $USER /Library/Python/2.7

test a simple hello world python program
  
  

Errors:

socket.error: [Errno 48] Address already in use  
`$ ps -fA | grep python`    
`501 26053 25926   0  1:25AM ttys001    0:00.17 python helloworld.py`   
`$ kill 26023`

`pgrep python`  
`pkill python`  