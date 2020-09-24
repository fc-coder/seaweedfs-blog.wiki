
### seaweedfs 不使用 Filer Server

seaweedfs is divided into three main modules: Master Server, Volume Server, Filer Server. For those who don’t care about the image address mapping, you can give up using Filer Server, upload the image directly to Volume Server, and use the address returned by Volume Server to access:

java-example：
```
     private  String upload(byte[] data,String upUrl) throws Exception{
        MultiValueMap<String, Object> findmap = new LinkedMultiValueMap<String, Object>();
        findmap.add("ttl", "10m");
        findmap.add("collection", "test");
        String findResult = restTemplate.postForObject(upUrl, findmap, String.class);
        if(findResult ==null){
            throw  new RuntimeException("Error Null");
        }
        JSONObject jsonObject= JSONObject.parseObject(findResult);
        String fid = jsonObject.getString("fid");
        if(fid==null){
            throw  new RuntimeException("fid ==null");
        }
        MultiValueMap<String, Object> map = new LinkedMultiValueMap<String, Object>();
        map.add("image", data); //The image data must be the first value of the map
        String uploadUrl = jsonObject.getString("publicUrl");
        String url = "http://"+uploadUrl+"/"+fid;
        return  restTemplate.postForObject("http://" + uploadUrl + "/" + fid, map, String.class);
    }
```

