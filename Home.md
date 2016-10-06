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