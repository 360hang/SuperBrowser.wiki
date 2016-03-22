支持的指令集

| 指令        | 参数说明           | 指令说明  |
| ------------- |:-------------:| -----:|
| app://category?category_id=1&category_name=影像 |	int category_id 分类ID <br/> string category_name 分类名  | 跳转到指定的分类页面  |
| app://wechat | |  跳转到微信 |
| app://weixin | |  跳转到微信 |
| app://apply | | 申请成为服务者 |
| app://copy?text=这里是要拷贝的文字 | string text 要拷贝的文字 | 拷贝文字到剪切板 |
| app://login?go=http://www.baidu.com/ | string go 登录后要加载的地址  | 使用App的登录 |
| app://share/button?photo=http://xxxx/xxxx.png&text=这里是分享的文字&url=http://www.baidu.com/ | string photo 图片URL <br/> string text 要分享的文字 <br/> string url 分享的URL    | 显示分享按钮，用户点击后，自动触发分享 |
| app://share?photo=http://xxxx/xxxx.png&text=这里是分享的文字&url=http://www.baidu.com/ | string photo 图片URL <br/> string text 要分享的文字 <br/> string url 分享的URL    | 分享链接 |
| app://video/play?url=http://xxx.mp4 | string url 要播放的视频 | 播放视频 |
| app://shop?shop_id=123 | int shop_id 店铺ID | 查看店铺详情 |
| app://product?product_id=123 | int product_id 服务ID | 查看服务详情 |
| app://order?product_id=123 | int product_id 服务ID | 下订单 |