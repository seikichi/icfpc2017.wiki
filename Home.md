Welcome to the icfpc2017 wiki!

## CI

http://ec2-13-114-31-190.ap-northeast-1.compute.amazonaws.com:8080/github-webhook

fuji:hiroshima

## Play Log

set `PUNTER_LOG_FILE` env var and run any punter. For example, 

```sh
> export PUNTER_LOG_FILE='/tmp/punter-#{punter_id}.log'
> ./simulator map/lambda.json ./pass/punter ./greedy/greedy
> ls /tmp
punter-0.log
punter-1.log
```

## Web Page

https://boiling-beyond-48562.herokuapp.com/viewer

fuji:hiroshima

## lambdaduct

https://icfpcontest2017.github.io/post/lambdaduct/

```sh
> brew install opam
> opam init
> opam pin add lambda-duct https://github.com/icfpcontest2017/lambda-duct.git
> eval $(opam config env)                                                                                                                                                              
```

port や log は適当に変えて下さい

```sh
> cd pass
> make
> lamduct --log-level 3 --game-port 9112 --client-instance-logfile log ./pass                                                                                           
```
