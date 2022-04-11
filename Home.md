# 文档

## Json 配置说明

### 实例

美团紧急购买 - 支付宝 - 自动选择送达时间

```json
{
  "name": "美团紧急购买 - 支付宝 - 自动选择送达时间",
  "steps": [
    {
      "condList": [
        {
          "node": {
            "className": "",
            "nodeKey": "",
            "packageName": "com.meituan.retail.v.android",
            "search": "PACKAGE_NAME"
          },
          "type": "APP_IS_BACKGROUND"
        }
      ],
      "handle": {
        "delay": 500,
        "nodes": [
          {
            "className": "",
            "nodeKey": "",
            "packageName": "com.meituan.retail.v.android",
            "search": "PACKAGE_NAME"
          }
        ],
        "type": "LAUNCH"
      },
      "isAlarm": false,
      "isManual": false,
      "name": "打开 app"
    },
    {
      "condList": [
        {
          "node": {
            "className": "com.meituan.retail.c.android.splash.SplashActivity",
            "nodeKey": "",
            "packageName": "",
            "search": "CLASSNAME"
          },
          "type": "EQ_CLASS_NAME"
        }
      ],
      "handle": {
        "delay": 500,
        "nodes": [
          {
            "className": "",
            "nodeKey": "跳过",
            "packageName": "",
            "search": "TXT"
          }
        ],
        "type": "CLICK_NODE"
      },
      "isAlarm": false,
      "isManual": false,
      "name": "点击跳过"
    },
    {
      "condList": [
        {
          "node": {
            "className": "",
            "nodeKey": "com.meituan.retail.v.android:id/img_shopping_cart",
            "packageName": "",
            "search": "ID"
          },
          "type": "NODE_EXIST"
        },
        {
          "node": {
            "className": "",
            "nodeKey": "com.meituan.retail.v.android:id/img_shopping_cart",
            "packageName": "",
            "search": "ID"
          },
          "type": "NODE_NOT_SELECTED"
        }
      ],
      "handle": {
        "delay": 500,
        "nodes": [
          {
            "className": "",
            "nodeKey": "com.meituan.retail.v.android:id/img_shopping_cart",
            "packageName": "",
            "search": "ID"
          }
        ],
        "type": "CLICK_NODE"
      },
      "isAlarm": false,
      "isManual": false,
      "name": "点击购物车"
    },
    {
      "condList": [
        {
          "node": {
            "className": "",
            "nodeKey": "我知道了",
            "packageName": "",
            "search": "TXT"
          },
          "type": "NODE_CAN_CLICK"
        }
      ],
      "handle": {
        "delay": 0,
        "nodes": [
          {
            "className": "",
            "nodeKey": "我知道了",
            "packageName": "",
            "search": "TXT"
          }
        ],
        "type": "CLICK_NODE"
      },
      "isAlarm": false,
      "isManual": false,
      "name": "点击我知道了"
    },
    {
      "condList": [
        {
          "node": {
            "className": "",
            "nodeKey": "返回购物车",
            "packageName": "",
            "search": "TXT"
          },
          "type": "NODE_CAN_CLICK"
        }
      ],
      "handle": {
        "delay": 0,
        "nodes": [
          {
            "className": "",
            "nodeKey": "返回购物车",
            "packageName": "",
            "search": "TXT"
          }
        ],
        "type": "CLICK_NODE"
      },
      "isAlarm": false,
      "isManual": false,
      "name": "点击返回购物车"
    },
    {
      "condList": [
        {
          "node": {
            "className": "",
            "nodeKey": "结算",
            "packageName": "",
            "search": "TXT"
          },
          "type": "NODE_CAN_CLICK"
        }
      ],
      "handle": {
        "delay": 0,
        "nodes": [
          {
            "className": "",
            "nodeKey": "结算",
            "packageName": "",
            "search": "TXT"
          }
        ],
        "type": "CLICK_NODE"
      },
      "isAlarm": false,
      "isManual": false,
      "name": "点击结算"
    },
    {
      "condList": [
        {
          "node": {
            "className": "",
            "nodeKey": "立即支付",
            "packageName": "",
            "search": "TXT"
          },
          "type": "NODE_CAN_CLICK"
        }
      ],
      "handle": {
        "delay": 100,
        "nodes": [
          {
            "className": "",
            "nodeKey": "立即支付",
            "packageName": "",
            "search": "TXT"
          }
        ],
        "type": "CLICK_NODE"
      },
      "isAlarm": false,
      "isManual": false,
      "name": "立即支付"
    },
    {
      "condList": [
        {
          "node": {
            "className": "",
            "nodeKey": "选择送达时间",
            "packageName": "",
            "search": "TXT"
          },
          "type": "NODE_EXIST"
        }
      ],
      "handle": {
        "delay": 0,
        "nodes": [
          {
            "className": "",
            "nodeKey": "-",
            "packageName": "",
            "search": "TXT"
          }
        ],
        "type": "CLICK_RANDOM_NODE"
      },
      "isAlarm": false,
      "isManual": false,
      "name": "自动选择送达时间"
    },
    {
      "condList": [
        {
          "node": {
            "className": "",
            "nodeKey": "提交订单",
            "packageName": "",
            "search": "TXT"
          },
          "type": "NODE_EXIST"
        },
        {
          "node": {
            "className": "",
            "nodeKey": "立即支付",
            "packageName": "",
            "search": "TXT"
          },
          "type": "NODE_CAN_CLICK"
        }
      ],
      "handle": {
        "delay": 100,
        "nodes": [
          {
            "className": "",
            "nodeKey": "确认支付",
            "packageName": "",
            "search": "TXT"
          }
        ],
        "type": "CLICK_NODE"
      },
      "isAlarm": false,
      "isManual": false,
      "name": "确认支付"
    },
    {
      "condList": [
        {
          "node": {
            "className": "",
            "nodeKey": "支付订单",
            "packageName": "",
            "search": "TXT"
          },
          "type": "NODE_EXIST"
        },
        {
          "node": {
            "className": "",
            "nodeKey": "展开更多支付方式",
            "packageName": "",
            "search": "TXT"
          },
          "type": "NODE_CAN_CLICK"
        }
      ],
      "handle": {
        "delay": 100,
        "nodes": [
          {
            "className": "",
            "nodeKey": "展开更多支付方式",
            "packageName": "",
            "search": "TXT"
          }
        ],
        "type": "CLICK_NODE"
      },
      "isAlarm": false,
      "isManual": false,
      "name": "展开更多支付方式"
    },
    {
      "condList": [
        {
          "node": {
            "className": "",
            "nodeKey": "支付订单",
            "packageName": "",
            "search": "TXT"
          },
          "type": "NODE_EXIST"
        },
        {
          "node": {
            "className": "",
            "nodeKey": "支付宝支付",
            "packageName": "",
            "search": "TXT"
          },
          "type": "NODE_EXIST"
        },
        {
          "node": {
            "className": "",
            "nodeKey": "支付宝支付",
            "packageName": "",
            "search": "TXT"
          },
          "type": "NODE_NOT_CHECKED"
        }
      ],
      "handle": {
        "delay": 100,
        "nodes": [
          {
            "className": "",
            "nodeKey": "支付宝支付",
            "packageName": "",
            "search": "TXT"
          }
        ],
        "type": "CLICK_NODE"
      },
      "isAlarm": false,
      "isManual": false,
      "name": "选择支付宝支付"
    },
    {
      "condList": [
        {
          "node": {
            "className": "",
            "nodeKey": "支付订单",
            "packageName": "",
            "search": "TXT"
          },
          "type": "NODE_EXIST"
        },
        {
          "node": {
            "className": "",
            "nodeKey": "确认支付",
            "packageName": "",
            "search": "TXT"
          },
          "type": "NODE_CAN_CLICK"
        }
      ],
      "handle": {
        "delay": 100,
        "nodes": [
          {
            "className": "",
            "nodeKey": "确认支付",
            "packageName": "",
            "search": "TXT"
          }
        ],
        "type": "CLICK_NODE"
      },
      "isAlarm": true,
      "isManual": true,
      "name": "确认支付"
    }
  ]
}
```