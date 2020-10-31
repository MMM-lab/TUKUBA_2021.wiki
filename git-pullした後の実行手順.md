# git pullした後の実行手順

## 特定のbranchの情報をpullする(remoteの最新情報をlocalに反映させる)

git pull origin 特定のbranch名

ex)
```
git pull origin main
```

## workspace下に移動して以下のコマンドを実行

```
catkin_make
```
```
source devel/setup.bash
```
