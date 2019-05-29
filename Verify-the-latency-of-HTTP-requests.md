## HTTP リクエストのレイテンシ検証

### 環境のセットアップ

frugalos プロセスは以下の方法で作成する。


```console
$ ./target/debug/frugalos create --id srv1 --data-dir /tmp/cluster1/srv1 --addr 0.0.0.0:3200 | tee /tmp/cluster1/srv1/frugalos.log
$ ./target/debug/frugalos start --data-dir /tmp/cluster1/srv1 --http-server-bind-addr 0.0.0.0:3100 | tee /tmp/cluster1/srv1/frugalos.log
$ ./target/debug/frugalos join --id srv2 --data-dir /tmp/cluster1/srv2 --addr 0.0.0.0:3201 --contact-server 0.0.0.0:3200 | tee /tmp/cluster1/srv2/frugalos.log
$ ./target/debug/frugalos join --id srv3 --data-dir /tmp/cluster1/srv3 --addr 0.0.0.0:3202 --contact-server 0.0.0.0:3200 | tee /tmp/cluster1/srv3/frugalos.log
```
    
    
検証で使うデバイスとバケツは以下の設定にする。


```console
$ curl -X PUT -d '{"file": {"id": "dev1", "server": "srv1", "filepath":"/tmp/cluster1/srv1/dev1.lusf"}}' http://127.0.0.1:3100/v1/devices/dev1
$ curl -X PUT -d '{"file": {"id": "dev2", "server": "srv2", "filepath":"/tmp/cluster1/srv2/dev2.lusf"}}' http://127.0.0.1:3100/v1/devices/dev2
$ curl -X PUT -d '{"file": {"id": "dev3", "server": "srv3", "filepath":"/tmp/cluster1/srv3/dev3.lusf"}}' http://127.0.0.1:3100/v1/devices/dev3
$ curl -X PUT -d '{"virtual": {"id": "root", "children": ["dev1", "dev2", "dev3"]}}' http://127.0.0.1:3100/v1/devices/root
$ curl -X PUT -d '{"dispersed": {"id": "test", "device":"root", "tolerable_faults": 1, "data_fragment_count": 2}}' http://127.0.0.1:3100/v1/buckets/test
```


### GET の起動時の検証

以下の手順を実行する。


1. 以下の設定ファイルを作る。

ファイルのパスは任意。

```yaml
frugalos:
  daemon:
    sampling_rate: 1.00
    stop_waiting_time_millis: 5000
  segment:
    mds_client:
      get_request_policy:
        type: 'speculative'
        timeout_millis: 50
      head_request_policy:
        type: 'speculative'
        timeout_millis: 50
```

2. 以下のコマンドで frugalos クラスタを起動する

```console
$ ./target/debug/frugalos --config-file /tmp/frugalos.yml start --data-dir /tmp/cluster1/srv1 --http-server-bind-addr 0.0.0.0:3100 | tee /tmp/cluster1/srv1/frugalos.log
$ ./target/debug/frugalos --config-file /tmp/frugalos.yml start --data-dir /tmp/cluster1/srv2 --http-server-bind-addr 0.0.0.0:3101 | tee /tmp/cluster1/srv2/frugalos.log
$ ./target/debug/frugalos --config-file /tmp/frugalos.yml start --data-dir /tmp/cluster1/srv3 --http-server-bind-addr 0.0.0.0:3102 | tee /tmp/cluster1/srv3/frugalos.log
```


3. 以下のコマンドでオブジェクトを PUT する。

PUT に失敗した場合はすべて 200/201 が返ってくるまで何度かやる。

```console
$ jo -a `for n in $(seq 1 1000); do jo method=PUT content=1024 url=http://0.0.0.0:3100/v1/buckets/test/objects/$n; done` > /tmp/req.json
$ hb run -i /tmp/req.json | hb summary
```


4. 以下のコマンドで GET 用のリクエストを生成する。

```console
$ jo -a `for n in $(seq 1 1000); do jo method=GET content=1024 url=http://0.0.0.0:3100/v1/buckets/test/objects/$n; done` > /tmp/req.json
```


5. frugalos プロセス(port 3100) を停止する
6. リーダーが決まるまで 10 秒程度待つ
7. frugalos プロセス(port 3100) を起動し(起動方法は上記と同じ)、直ちに以下のコマンドを実行する

```console
$ hb run -i /tmp/req.json | hb summary
```

レイテンシの最大値が 1 秒以下であれば OK。


### GET の停止時の検証

以下の手順を実行する。


1. 以下の設定ファイルを作る。

ファイルのパスは任意。

```yaml
frugalos:
  daemon:
    sampling_rate: 1.00
    stop_waiting_time_millis: 5000
```

2. 以下のコマンドで frugalos クラスタを起動する

```console
$ ./target/debug/frugalos --config-file /tmp/frugalos.yml start --data-dir /tmp/cluster1/srv1 --http-server-bind-addr 0.0.0.0:3100 | tee /tmp/cluster1/srv1/frugalos.log
$ ./target/debug/frugalos --config-file /tmp/frugalos.yml start --data-dir /tmp/cluster1/srv2 --http-server-bind-addr 0.0.0.0:3101 | tee /tmp/cluster1/srv2/frugalos.log
$ ./target/debug/frugalos --config-file /tmp/frugalos.yml start --data-dir /tmp/cluster1/srv3 --http-server-bind-addr 0.0.0.0:3102 | tee /tmp/cluster1/srv3/frugalos.log
```


3. 以下のコマンドでオブジェクトを PUT する。

PUT に失敗した場合はすべて 200/201 が返ってくるまで何度かやる。

```console
$ jo -a `for n in $(seq 1 1000); do jo method=PUT content=1024 url=http://0.0.0.0:3100/v1/buckets/test/objects/$n; done` > /tmp/req.json
$ hb run -i /tmp/req.json | hb summary
```


4. 以下のコマンドで GET 用のリクエストを生成する。

```console
$ jo -a `for n in $(seq 1 1000); do jo method=GET content=1024 url=http://0.0.0.0:3100/v1/buckets/test/objects/$n; done` > /tmp/req.json
```

5. 以下のコマンドを実行する

```console
$ hb run -i /tmp/req.json | hb summary
```

6. 5 と同時に frugalos プロセス(port 3101) を以下のコマンドで停止する

```console
$ ./target/debug/frugalos stop --rpc-addr 0.0.0.0:3201
```

`hb` の結果でレイテンシの最大値が 1 秒以下であれば OK。 HTTP status code 500 が出てしまうのは避けられないため、数十個程度なら無視して良い。