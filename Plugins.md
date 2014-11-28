插件开发
===

Greys支持使用使用javascript脚本进行插件的开发，以下是插件开发的模版

```javascript

greys.exports.hello = {

    sort : 7,
    desc : "命令的解释",
      eg : [
             "命令例子1",
             "命令例子2",
             "命令例子3"
           ],
    
    args.nameds : [
                      {
                              named : "参数名称1",
                           hasValue : "是否有数值",
                               desc : "参数描述"
                      },

                      {
                              named : "参数名称2",
                           hasValue : "是否有数值",
                               desc : "参数描述"
                      }

                  ],

    args.indexs : [

                      {
                          named : "参数名称3",
                          index : "参数位置",
                        require : "是否必填"，
                           desc : "参数描述"
                      },

                      {
                          named : "参数名称4",
                          index : "参数位置",
                        require : "是否必填"，
                           desc : "参数描述"
                      },

                  ],

    

}

```