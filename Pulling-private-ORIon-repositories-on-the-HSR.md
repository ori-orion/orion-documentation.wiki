Thanks to Benoit for the advice below: 

## SSH Key Forwarding
When you ssh into the HSR with the -A option, it forwards the ssh keys that are on your computer to the HSR without copying them. It allows you to clone private repositories. 
```
ssh -A administrator@hsrb
```

But to commit code, it's slightly more complicated: https://wiki.oxfordrobots.com/display/howto/Use+GIT+on+a+remote+host+via+SSH+with+your+own+git+user+details. 

So it's easy to clone or commit code remotely without needing to have ssh keys on the robot.