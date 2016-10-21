## 1. 介绍

七牛提供一个专供开发者使用的sdk，具体的内容这可参考[七牛云储存]()

## 2. 关于七牛适配thinphp

### 2.0 关于thinkphp版本

这里使用的版本是thinkphp3.2.3

### 2.1 上传sdk

由于tp中__内置了__ 上传类的sdk，所以可以直接使用thinkphp的upload方法，当然可以选择自己载入compose的sdk使用，两者在使用上截止到2016年10月20日为止没有显著区别和错误，但值得注意的是thinkphp自带的方法没有关于空间管理和其他相关除上传以外的sdk操作。

```php
$setting = array (
	'maxSize' => 5 * 1024 * 1024,//文件大小
	'rootPath' => './',
	'saveName' => array ('uniqid', ''),
	'driver' => 'Qiniu',
	'driverConfig' => array (
		'secretKey' => 'your_SK',
		'accessKey' => 'Your_AK',
		'domain' => 'your_domain',
		'bucket' => 'your_bucket',
	));
$Upload = new \Think\Upload($setting);
$info = $Upload->upload($_FILES);
if(!$info) {// 上传错误提示错误信息
	var_dump(upload->getError());
}else{// 上传成功
	echo "success";
}

```
### 2.2 删除sdk

由于没有自带的方法，所以我们需要通过autoload的方法载入，这里不介绍Vendor方法，相关内容可以查阅[thinkphp 3.2.3官方文档]()，这里的目录文件为./ThinkPHP/Library/vendor/auto/autoload.php

```php
//在使用前切记需要载入命名空间
//use Qiniu\Auth;
//use Qiniu\Storage\BucketManager;

Vendor('auto.autoload');
$settings = array(
	'secretKey' => 'your_SK',
	'accessKey' => 'Your_AK',
	'domain' => 'your_domain',
	'bucket' => 'your_bucket',
);
	
$accessKey = $settings["accessKey"];
$secretKey = $settings["secretKey"];
//初始化Auth状态：
$auth = new Auth($accessKey, $secretKey);
//初始化BucketManager
$bucketMgr = new BucketManager($auth);
//你要测试的空间， 并且这个key在你空间中存在
$bucket = $settings["bucket"];
//删除$bucket 中的文件 $path
$err = $bucketMgr->delete($bucket, $path);
echo "\n====> delete $path : \n";
if ($err !== null) {
	var_dump($err);
} else {
	echo "Success";
}
```
> 1.tips:需要注意的是error是一个对象，它附带的属性都是private的，需要通过getResponse(),code()和message()来访问对应的信息
> 2.如果没有使用过命名空间，请注意，use必须在class外使用，在class中不允许加载其他的命名空间。

### 3. 
