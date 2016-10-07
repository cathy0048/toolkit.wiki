Welcome to the toolkit wiki!

主要是给自己看的，用来记录一些些测试工具过程中，经常需要用到一些技巧。时间关系，先比较随意记录下……

将数组或arraylist转化为字符串，并以某个字符分隔
//设置分阶段价格，并转化成字符串，用，分割
ArrayList stepPriceList =  new ArrayList<String>();
for(int stepNo = 1; stepNo <= stepCount;stepNo++){
    stepPriceList.add(stepNo + ":10000");
}
String something = StringUtil.join(stepPriceList.iterator(), ',');


获取url中的参数
package com.taobao.daogoubao.helper;


import java.net.MalformedURLException;
import java.net.URL;
import java.util.Hashtable;
import java.util.Map;

/**
 * Created by bingmeng.jbm on 2016/8/1.
 */
public final class URLParser {

    /*
    解析url，返回参数的键值对
     */
    public static Map<String,String> parse(String url) {
        try {
            URL aURL = new URL(url);
            String query = aURL.getQuery();
            String[] queryArr = query.split("&");
            Map<String,String> params = new Hashtable<String, String>();
            //另一种迭代模式是？
            for (String param : queryArr) {
                String[] paramPair = param.split("=");
                String key =  paramPair[0];
                String value =  paramPair[1];
                params.put(key,value);
                System.out.println(key + "=" + value );
            }

            return params;
        } catch (MalformedURLException e) {
            throw new IllegalArgumentException("error when parse " + url,e);
        }
    }   
}


3.json字符串，增加一个新的键值对
 String url = " http://buy.m.tmall.com/order/confirmOrderWap.htm?buyNow=true&quantity=1&itemId=534972732188&skuId=3193117520019&exParams={\"fromO2O\":\"1\",\"o2oKey\":\"fbb516e42c84c983bed478ec5209a11f\"}";
        Map<String,String> urlParams = URLParser.parse(url);
        JSONObject exJSONObject = JSON.parseObject(urlParams.get("exParams"));
        exJSONObject.put("buyFrom","tmall_h5_detail");
        System.out.println(exJSONObject.toString());

打印结果：{"buyFrom":"tmall_h5_detail","fromO2O":"1","o2oKey":"fbb516e42c84c983bed478ec5209a11f"}


4.对于从url中获取的经过编码的参数值要反解,如：exParams=%7B%22fromO2O%22%3A%221%22%2C%22o2oKey%22%3A%22dc6d495385c158e6448c62d70d52c0de%22%7D
URLDecoder.decode(exParams,"UTF-8")

结果为：{"buyFrom":"tmall_h5_detail","fromO2O":"1","o2oKey":"fbb516e42c84c983bed478ec5209a11f"}
