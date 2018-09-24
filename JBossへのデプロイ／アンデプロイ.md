## 1. サーバの起動
{JBossホーム}/bin/standalone.bat

## 2-1. 管理CLIの起動
{JBossホーム}/bin/jboss-cli.bat

参考：[管理CLIの起動](https://access.redhat.com/documentation/ja-jp/jboss_enterprise_application_platform/6.3/html/administration_and_configuration_guide/Launch_the_Management_CLI1)

## 2-3. Webサーバーに接続
connect

## 2-4. デプロイ／アンデプロイ
### デプロイ
deploy {デプロイするWarのフルパス}<br/>
　例：deploy /path/to/test-application.war<br/>
　※ワイルドカード不可<br/>

### アンデプロイ
undeploy {アンデプロイするWar}<br/>
　例：undeploy test-application.war<br/>
　※ワイルドカード可<br/>

参考：[アプリケーションのデプロイ](https://access.redhat.com/documentation/ja-jp/red_hat_jboss_enterprise_application_platform/7.0/html/configuration_guide/deploying_applications#deploying_apps_using_cli)