Twistcliの取得はこんな感じ

<pre> curl -k -u $tl_user:$tl_pass --output twistcli https://asia-northeast1.cloud.twistlock.com/anz-3051008/api/v1/util/twistcli </pre>


Twistcliでのパラメーターの指定はこんな感じ

<pre> ./twistcli images scan --address https://asia-northeast1.cloud.twistlock.com/anz-xxxx -u $tl_user -p $tl_pass --vulnerability-threshold critical --only-fixed --compliance-threshold critical nginx:latest </pre>

いずれもConsoleのURLはManage>System>Downloadsの

Path to Console

にあるものを使い、クレデンシャルはAPIキー＋APIシークレットキーを使う