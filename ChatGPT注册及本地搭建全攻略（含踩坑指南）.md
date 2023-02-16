知乎、公众号、csdn、掘金都卡的死死的。所以只能发github了。

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/5fb2713580a04abbb4fa0498f68b244e~tplv-k3u1fbpfcp-zoom-1.image)

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/dfb236774fe345c98e201202b4b138f5~tplv-k3u1fbpfcp-zoom-1.image)

* * *

## 正文开始

​最近chatGPT火起来了，一个之前不知道叫啥的公司，突然推出了一个非常牛逼的软件，然后可以以跟人类交互式互动的方式，回答你的各种各样的问题，比常规的搜索引擎好了不是一点半点，要不然也不至于微软、谷歌、百度都急得不行，都在着急做竞品。  


网上的介绍一大堆，这里截取知乎其中一个作者的介绍放在下面：  


  


> 近期OpenAI发布了ChatGPT，因其高质量的回答、高效获取信息的方式、以及非常直观的交互体验，让它在发布后大受关注。上线还不到一周时间，ChatGPT已经达到了百万用户级别。  
> ChatGPT 实际上是一种聊天机器人模型，它的交互界面简洁，只有一个输入框，AI将根据输入内容进行回复，并允许在一个语境下持续聊天。不少体验过的人甚至认为，ChatGPT可能会代替程序员和搜索引擎。  
> <https://zhuanlan.zhihu.com/p/593564401>

因为原作者里面的操作步骤有很多省略的地方，昨天经过我一天的折腾，把坑都踩了差不多，这里就补充一些坑点，避免大家二次踩坑。

ChatGPT国内因为政策原因，不能直接访问，所以只能绕路，常规的绕路是代理，但是不太稳定，我自己之前找到的收费的，也不行，各种问题。所以我也是使用了知乎的这个作者的思路，购买一台欧美之类的云主机，然后在云主机上进行操作。  


所以要想使用ChatGPT，有3道拦路虎，一个是国外的邮箱，一个是国外的手机号，最后一个就是国外的网络了。

因为我这里采用的是知乎作者的思路，在国内的网站上购买了一台国外云主机，所以注册国外的邮箱，这一点自动可以解决了。唯一麻烦的就是国外的手机号，国外的手机号，我昨天尝试过各种免费获取短信验证码的平台，尝试半天，最后放弃，使用了原作者提供的一个网站，大概1$,6、7块钱RMB的样子。最后问题得到解决。好了，思路就是这个思路，下面说具体的操作步骤。  


**操作步骤1**

国内购买云主机，选择如下所示效果的主机。具体购买流程为：  


点击产品-热门产品-云服务器

  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/012c2df6a5514fd4bed6b359c984faf5~tplv-k3u1fbpfcp-zoom-1.image)

  


点击，立即选购

  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/23c0c69ff9824204b4e495bdd1ea9cde~tplv-k3u1fbpfcp-zoom-1.image)

  


选择自定义配置-竞价实例-欧洲和美洲-硅谷-随机可用区

  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/cbf2bddb0dad4a038628a7dc059bd020~tplv-k3u1fbpfcp-zoom-1.image)

  


费用在选择竞价实例后，使用默认配置2核2GB后，费用大概在1小时1毛2，费用还是很低的。昨天我本人测试半天，费用才不到1块钱，还是很合适的，具体的账单，后面有说明。

### ***注意，如果服务器选不出来硅谷之类的服务器，就是因为你刚实名认证没有刷新的原因，重新登陆即可。***

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/00926d962a7e4d3cb415630ba1f6b76a~tplv-k3u1fbpfcp-zoom-1.image)

  


选择Windows镜像，然后就可以使用Windows系统自带的远程桌面去连接服务器了，选择windows任意一个镜像，然后点击下一步，弹窗提示确认已知风险（*注：这里的风险是，这个主机是竞价获取到的，后续服务器可能会随时被回收掉，所以不要在这个服务器上保留有价值的东西，切记！* ），进入下一步。  


  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/3b5997d6704c49bcb42592654f51f150~tplv-k3u1fbpfcp-zoom-1.image)

  


在网络宽带配置页面，依次选择-免费分配独立公网IP-按使用流量-宽带值进度条拖到10Mbps-安全组选择系统提供的一个即可-点击下一步，最终效果如下图所示。（*注：公网IP，必须要有，没有没法连接服务器，宽带，建议选择10M的，大概下载速度在1-2M/S，可以保证远程桌面时，不会太卡，安全组，就是防火墙的设置，不配置的话，默认的3389端口号没法访问，3389就是用于Windows远程桌面使用的端口号*）  


  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/69e65c48134c4b63b6505c1116cf1e29~tplv-k3u1fbpfcp-zoom-1.image)

### ***如果安全组，不能直接选择，需要手动添加3389端口号，具体做法如下截图，实例-更多-安全组-配置安全组***

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/1c99ee1e6f834c18b73ae49877d5c0b2~tplv-k3u1fbpfcp-zoom-1.image)

进入安全组设置页面，点击-添加规则-端口号选择3389，来源写：0.0.0.0/0，即可。

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/24313228db8146f39ff01e8bce3d06dc~tplv-k3u1fbpfcp-zoom-1.image)

然后设置密码后， 点击下一步，比较简单不多说了。

  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/79a43ae6ba524c27acf15c1f8660a5b7~tplv-k3u1fbpfcp-zoom-1.image)

  


下一步的页面，就是下单付款页面

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/e1fb485c9a614f65862d2618aa94e1d0~tplv-k3u1fbpfcp-zoom-1.image)

  


但是这里因为选择的是按小时收费，所以需要先去自己的账号里面充值才行，回到腾讯云的首页（不要关闭之前配置的页面），点击控制台，查看费用信息，点击充值，也不用多充，我这里冲了20，你可以冲5块，10块的。

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/7eb9aae6039345b18321785c9402d46b~tplv-k3u1fbpfcp-zoom-1.image)

  


  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/9c8d385483294078b5163fec695d83a0~tplv-k3u1fbpfcp-zoom-1.image)

  


充值完成后，再回到刚才的页面，点击开通就可以了，然后进入到云服务器-实例页面，就可以看到自己购买成功的主机页面了。我这里选择的是美国硅谷的。

  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/bbc859df03074efcbd93ed372f540037~tplv-k3u1fbpfcp-zoom-1.image)

  


  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/ae588c2943c24e709a9cde01f676f049~tplv-k3u1fbpfcp-zoom-1.image)

  


  


**操作步骤2**

访问云主机，然后注册ChatGPT ***（如果远程桌面访问费劲，就直接通过页面访问服务器，点下图的登陆按钮，截图如下）***

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/d6d6ee397d99435d88346953aad85a19~tplv-k3u1fbpfcp-zoom-1.image)

然后再下面图里面输入你的云主机的密码，就可以直接在浏览器里面访问云主机了，这种的比较稳定，就是卡了点。

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/d9a7e07078214d338fe8cfd9164a75b4~tplv-k3u1fbpfcp-zoom-1.image)

**登陆后的页面长下面的样子，然后就是打开浏览器访问网址开始第二步注册就行了。**

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/822e6f72aa524b85b0bc15a2bb05e6fd~tplv-k3u1fbpfcp-zoom-1.image)

  


如果你使用的是windows电脑，开始菜单里面，搜索远程桌面，就可以通过远程桌面进行连接了，如果连接不上，可以找腾讯的官方客服，让他们帮忙协查。我的问题就是，网页可以访问，但是远程桌面访问不了。我是Mac，界面跟window的不太一样，都是3个内容，公网IP地址、用户名、密码，用户名是Administrator，密码是你前面设置的。

如下是Mac里面的软件截图界面，remote desktop（实话实说，不稳定，不好用，我昨天用台式机windows的远程桌面，连接特别稳定）。

  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/d1578e5908c04d1aa37ff1641b2af18a~tplv-k3u1fbpfcp-zoom-1.image)

  


连接上之后，就是打开网页，输入chatgpt，找到他的官网，然后注册了。

官网如下[https://openai.com/blog/chatgpt/](https://link.zhihu.com/?target=https%3A//platform.openai.com/login/)，需要注意的是远程桌面，默认情况下，可以在宿主机之间互相复制粘贴，所以如果感觉远程桌面卡，可以在外面复制完网址，之间粘贴到里面去。如下为他的官网 **，点击下面的API，里面有注册的入口，**

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/268ce7e89ade454d91e891a803d2b9b7~tplv-k3u1fbpfcp-zoom-1.image)

然后点击sign up，进行注册

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/d55cddaffa204568a1cf8f3829322198~tplv-k3u1fbpfcp-zoom-1.image)

点击sign up

  


  


  


建议使用国外的邮箱，因为我这里有谷歌的邮箱，我就直接填进去了，没有的话，建议注册一个，因为现在服务器本身就是美国的，所以访问谷歌没有任何问题，谷歌邮箱地址是：mail.google.com,然后点击continue继续。

  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/75d9ffc2e35244a2849d61f6cb00a37e~tplv-k3u1fbpfcp-zoom-1.image)

  


然后设置登陆密码，点击continue,密码要求8位数至少，大小写数字啥的。

  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/7602d6ad223143aba75b3c22c789400e~tplv-k3u1fbpfcp-zoom-1.image)

  


中间时不时弹出来的真人识别，点击就行了，或者等一会他就自动跳转到下一个页面了。

  


![]()

  


然后就是邮箱验证，邮箱里面有个链接，点击后，就可以了，这里需要说明的是，为啥不建议用国内邮箱，因为慢，不稳定，还有一个是，有的人在宿主机里面点击验证，他这里会校验，你是不是在***同一台主机注册和访问邮箱里面的校验链接***，否则的话，就是校验失败之类的。所以还是在服务器那边全程操作即可。

  


![]()

  


如下为谷歌邮箱

![]()

  


  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/1ada65ff0ccf4b36a25581dbf38dc400~tplv-k3u1fbpfcp-zoom-1.image)

  


校验通过后，就进入最刺激的手机号校验环节，我昨天也是尝试半天，才最终成功的。也是用的知乎作者提供的网站，我自己找的免费的收取短信验证码的网站，都被用烂了。  


**操作步骤3**

使用国外手机号，注册chatgpt

我这里使用的是这个网站，不是给他做广告，各位有自己的更好，

[https://sms-activate.org/](https://link.zhihu.com/?target=https%3A//sms-activate.org/) （***这个网址最大的问题，不稳定，会卡，会莫名其妙的让你访问不了，多试几次就行了，没啥办法，如果美国手机号提示获取频繁，就换英国/德国之类的国家手机号试试，有知乎的不少同学测试成功了***）

  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/cd177b8b2c0549f0b4c64dc7617ba3a8~tplv-k3u1fbpfcp-zoom-1.image)

  


使用流程，就是先注册登录，因为可以切换到中文，我就不多解释了，点击注册登录后，然后选择左下角的openAI,里面有各个国家的可用手机号，收费的，然后点击加购物车后，就会提示你余额不足，你去充值即可，充值最低0.5$,2.55元，我这里选择的是美国的服务器，所以我的手机号用的也是美国，我之前选了一个其他国家的手机号，结果验证码死活不能获取，所以选择美国的手机号，美国的略微贵，也就是1美元，用支付宝扫码支付后，然后就可以使用了。  


  


![]()

  


  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/5bdcd922b8e444598b4302eefc830195~tplv-k3u1fbpfcp-zoom-1.image)

  


如果购买成功后，就会在20分钟内，你获取到验证码，他显示在页面上，也就是如下图所示位置，如果你没有获取到，他会给你退钱到余额里面去。  


  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/69cda108cde6461d81aaab7289b3a196~tplv-k3u1fbpfcp-zoom-1.image)

  


把网址上给你的手机号，填写到chatgpt的网站上，点击send code就可以获取到验证码后，回填到chatgpt网站了。这里关键点，就是服务器IP地址和手机号建议是一个国家的，我重试多次失败后，更换为美国的手机号，再次重试后，成功了。

  



  
![](https://pic2.zhimg.com/80/v2-049bf35e44e8184c186d5336618df65d_1440w.webp)

成功之后，就已经成功99%了。  

![](https://pic4.zhimg.com/80/v2-aa01470f00950f6447bde5e80c40d203_1440w.webp)
  


  


这样就注册成功了。

**使用方法1**  


playground试玩

下一步就是使用了，因为国内没法直接访问他的网站，如果只是单纯的想在服务器里面玩玩，点击playground就可以测试了，如下为测试效果，输入内容后，点击左下角的submit,就可以了测试了，我这里多次点击后就一直在输出内容。  


  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/b964229cbc114c4798cce6baad240295~tplv-k3u1fbpfcp-zoom-1.image)

  


  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/6d5c1aafa80f41079449dffaf891bba5~tplv-k3u1fbpfcp-zoom-1.image)

  


  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/df1205e0ad9443b49fcfe46b03d178b6~tplv-k3u1fbpfcp-zoom-1.image)

  


多次点击submit，就会一直写东西出来。

有的说人比较好看的，人机交互页面是另外一个网址，

[https://chat.openai.com/chat](https://link.zhihu.com/?target=https%3A//chat.openai.com/chat)

![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/1ab3c913adea4a2b94854a513d764fdc~tplv-k3u1fbpfcp-zoom-1.image)

### 使用api keys，本地调用（***需要代码基础，安装Python环境，安装pycharm，本文就不赘述了，网上有教程***）

### 为了让我们脱离服务器就可以直接使用（***脱离服务器的作用，就是不再用腾讯云服务器，因为那边还在收费，所以注册完，就可以把服务器注销掉了***），我们就需要用到api keys了。点击右上角自己的账号-view api keys

  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/e156516ad4c74979bcaf3e4dcf2950ea~tplv-k3u1fbpfcp-zoom-1.image)

  


进入到生成api-keys的页面后，点击create 生成，需要注意的是secret key生成的时候是个弹窗，一不小心就会被关了，需要再次生成，然后把key复制粘贴出来，就可以使用python去实现调用了。

  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/5b27eee6f20e488fb3e9a65b007d49ce~tplv-k3u1fbpfcp-zoom-1.image)

  


  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/34ae0005a76f41828010d26c7c9806d2~tplv-k3u1fbpfcp-zoom-1.image)

  


然后服务器，就可以暂时不用了，可以断开了，打开pycharm，复制粘贴如下代码：  


```
def regpt():
    import openai
    openai.api_key = '你的key这里写上面获取到api key，不要删除引号'
​
    response = openai.Completion.create(
        model='text-davinci-003',
        prompt=input("请输入你的问题:"),
        temperature=1,
        max_tokens=4000,
        top_p=1.0,
        frequency_penalty=0.0,
        presence_penalty=0.0,
    )
​
    print(response.choices[0].text)
​
if __name__ == '__main__':
    for x in range(10000):
        regpt()
```

然后在命令行里面 使用pip install openai，下载相应的库，我是mac用的是python3，所以是pip3，你是windows，就直接pip就可以了。  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/fbeeacc1e9cf4d26ba93c56f71231b98~tplv-k3u1fbpfcp-zoom-1.image)

  


好了，如下就是执行后的效果了，当然里面还有很多的参数，各位可以去官网，或者百度查各种资料去研究了。

  


![](https://p3-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/f2ef0e212cec48c2a75b73688c026c85~tplv-k3u1fbpfcp-zoom-1.image)

  


可以看出来，还是比较强大的，就是这个国内现在限制的太死，搞起来真难，估计也是为了提升大家的技术水平吧，毕竟不能学习不好赖桌子。

因为微信公众号平台，不知道被那个傻鸟给举报了，所以就发到这里来了。


![image.png](https://p6-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/96e48844646c4d0291a8c8b2bcceef95~tplv-k3u1fbpfcp-watermark.image?)

## 无偿赞助

如果本文够帮助到您，不介意的话，请作者喝一杯咖啡吧:)，作者不会在支付宝上回复任何信息，有问题请加微信私聊：wanxinjiaoyu666,备注chatgpt

![](https://p6-juejin.byteimg.com/tos-cn-i-k3u1fbpfcp/dceccb0a7d654f709348b032d3fa379f~tplv-k3u1fbpfcp-watermark.image?)




