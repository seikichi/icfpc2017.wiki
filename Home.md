Welcome to the icfpc2017 wiki!

## AI 対戦

いつものやる気が足りないやつは [CI](http://ec2-13-114-31-190.ap-northeast-1.compute.amazonaws.com:8080/job/battle-internal-punters-by-simulator/%E3%83%97%E3%83%AD%E3%83%83%E3%83%88/)．[中身](https://github.com/seikichi/icfpc2017/blob/master/bin/ci-battle-punters)．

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
