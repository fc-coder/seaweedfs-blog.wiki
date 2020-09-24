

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

