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
`package com.taobao.daogoubao.helper;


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

    public static void main(String[] args) {
        String url = "http://h5.m.taobao.com/cart/order.html?cartIds=279966471737&buyNow=false&hybrid=true&exParams=%7B%22o2oDeliveryType%22%3A%22inshop%22%2C%22o2o%22%3A%22crm%22%7D";
        parse(url);
    }
}
`
