wallet包里包含了Doughnut钱包的主要功能实现类，WalletManager、JtServer和WalletSp。

* WalletManager

WalletManager类实现了IWallet接口，实现的方法主要有创建钱包、删除钱包、导出二维码图片、导入私钥、导入KeyStore、获取私钥、转账、获取交易记录、获取余额、获取所有的token时价、获取所有tokens。
```android
// 创建钱包
WalletManager.getInstance(CreateNewWalletActivity.this).createWallet(walletPwd, walletName, new ICallBack() {
    @Override
    public void onResponse(Object response) {
        String address = (String) response;
        ......
    }
});
```
WalletTest类为测试用例可供参考。

***

* JtServer

JtServer类主要实现了节点切换功能。
```android
JtServer.getInstance(appContext).changeServer("wss://s.jingtum.com:5020", true);
```
JtServerTest类为测试用例可供参考。

***

* WalletSp

WalletSp类是本地钱包信息管理类，主要保存钱包信息到SharedPreferences。
```android
//获取钱包名称
mWalletName = WalletSp.getInstance(this, mWalletAddress).getName();

//获取所有钱包地址
List<String> wallets = WalletSp.getInstance(appContext, "").getAllWallet();
```