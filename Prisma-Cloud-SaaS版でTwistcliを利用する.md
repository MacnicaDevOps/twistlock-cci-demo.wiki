Twistcliの取得はこんな感じ

>  curl -k -u $tl_cred --output twistcli https://asia-northeast1.cloud.twistlock.com/anz-3051008/api/v1/util/twistcli


Twistcliでのパラメーターの指定はこんな感じ

>  ./twistcli images scan --address https://asia-northeast1.cloud.twistlock.com/anz-3051008 -u $tl_u3 -p $tl_p3 --vulnerability-threshold critical --only-fixed --compliance-threshold critical nginx:latest

いずれもConsoleのURLはManage>System>Downloadsの

Path to Console

にあるものを使い、クレデンシャルはAPIキー＋APIシークレットキーを使う