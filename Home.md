## 安装

首先通过`npm`命令行将`react-amap-sdk`安装到项目中，命令如下：

```shell
npm i --save react-amap-sdk
```

## 使用

安装完毕之后，您就可以在您的组件中调用`react-amap-sdk`相关组件，一个基本的使用示例如下：

```jsx
import React from 'react'
import { Map, Marker } from 'react-amap-sdk'

class BasicDemo extends React.Component {
  constructor(props) {
    super(props)
    this.state = {
      version: '1.4.8',
      markerPosition: [104.068957, 30.537758],
      center: [104.068968, 30.537758],
    }
  }
  render() {
    const {
      markerPosition,
      center,
    } = this.state
    return (
      <div className='marker_demo'>
        <Map
          mapKey=''
          version='1.4.8'
          width={300}
          height={300}
          center={center}
        >
          <Marker
            position={markerPosition}
            onClick={e => {
              console.log('我被点击了', e)
            }}
          />
        </Map>
      </div>
    )
  }
}

export default BasicDemo
```

上面的例子展示`Map`和`Marker`两个组件，`Map`是一个地图的容器组件它核心提供了地图的初始化功能。其他的所有地图组件都是放置在`Map`组件中。


## 加载方式

`Map`组件提供了两种加载高德地图的方式，一种是使用`Map`组件去创建script加载对应的js。另一种方式就是您自己在html中加载对应的script。两种方式示例如下：

`Map`组件加载高德地图SDK

```jsx
<Map
  mapKey={this.state.key}
  version={this.state.version}
  plugin={this.state.plugin}
>
  <InfoWindow offset={this.state.offset}>
    <div>infoWindow content</div>
  </InfoWindow>
</Map>
```

上面的示例为使用`Map`组件去加载高德地图sdk，具体的解释如下：

* mapKey: 您在高德地图申请的key

* version: 您想要使用的版本，如：version="1.4.8"

* plugin: 您想要使用高德地图的插件，如：plugin={['AMap.MouseTool', 'AMap.PolyEditor']}

script脚本加载高德地图SDK，手动在html中插入scirpt引入高德sdk，并且在Map组件中使用customLoad属性即可

```jsx
<Map
  customLoad
/>
```

## 组件属性

在所有的组件中都可以使用高德地图SDK所提供的属性，举个例子：在高德地图的`Marker`组件的构造函数中有一个`MarkerOptions`对象属性。这个`MarkerOptions`对象属性包含了`Marker`所有的信息，其中关键的有`position`、`offset`、`icon`、`content`等等。这些属性可以直接在`react-amap-sdk`的`Marker`中直接使用。因为`react-amap-sdk`保持了和高德地图相同的属性命名方式。示例代码如下：

```jsx
<Map>
  <Marker
    position={this.state.position}
    offset={this.state.position}
    icon={this.state.icon}
  />
</Map>
```

## 组件内容

在`Marker`和`InfoWIndow`两个组件中，可以提供一个dom元素作为组件的显示内容。在`react-amap-sdk`中并不会直接传递一个dom元素。而是使用它们的子组件作为显示的内容。示例代码如下：

```jsx
<Map>
  <Marker
    position={this.state.position}
  >
    <div>
      使用DOM元素作为Marker显示的内容
    </div>
  </Marker>
</Map>
```

```jsx
<Map>
  <InfoWindow
    position={this.state.position}
  >
    <div>
      使用DOM元素作为InfoWindow显示的内容
    </div>
  </InfoWindow>
</Map>
```