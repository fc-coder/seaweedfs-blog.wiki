seaweedfs 说明-ttl过期说明

参考源码，ttl过期是在volume-servce 发送心跳时候进行判断，判断的规则大概是当前时间是否大于最后一次写入时间+ttl,数据汇报给master，master 发送删除消息给对应的volume server
代码：



weed/storage/store.go:208
```
if !v.expired(s.GetVolumeSizeLimit()) {
				volumeMessages = append(volumeMessages, v.ToVolumeInformationMessage())
			} else {
				if v.expiredLongEnough(MAX_TTL_VOLUME_REMOVAL_DELAY) {
					deleteVids = append(deleteVids, v.Id)
				} else {
					glog.V(0).Infoln("volume", v.Id, "is expired.")
				}
}
```