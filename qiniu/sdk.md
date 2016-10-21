## 1. 介绍

七牛提供一个专供开发者使用的sdk，具体的内容这可参考[七牛云储存]()

## 2. 关于七牛适配thinphp

### 2.1 上传sdk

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
        $res       = res('some undefined error',false,true);
        if(!$info) {// 上传错误提示错误信息
                \Think\Log::record("the upload failed" . $info,'info');
                $res = res($Upload->getError(),false,true);
            }else{// 上传成功
                \Think\Log::record("the upload is finished,and qiniu return info :" . $info,'info');
                $sphoto = M('sphoto');
                // $dataList = array();
                $dataIdList = array();
                // 读取完成->解析数据
                foreach ($info as  $key => $value) {
                    $dataIdList[] = $sphoto->add(array(
                        'path'=> 'http://obqt66he8.bkt.clouddn.com/' . str_replace('/','_',$value['name']),
                        'sid' => $sid,
                    ));
                }
                //解析完成->写入数据库
                // $result = $sphoto->addAll($dataList);//回执是自增字段id
                //response中返回id列表，用以标示图片
                $res = res($dataIdList,true,false);
            }
        }
        $this->ajaxReturn(json_encode(array('res'=>$res,'info'=>$info)),'json');

```