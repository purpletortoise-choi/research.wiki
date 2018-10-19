### Webpack
---
웹팩은 모듈 번들러입니다. 웹팩은 지정한 메인 파일에서 시작해 자바스크립트의 require 과 import 문을 참고해 프로젝트의 모든 의존성을 조사하고 로더를 이용해 처리한 후 번들로 묶은 자바스크립트 파일을 생성합니다. 모든 파일을 하나의 파일로 합쳐 성능을 향상시킬 수 있습니다.
### Webpack Configuration
---
webpack.config.js
```js
const webpack = require("webpack");
module.exports = {
  entry: {
    app: ""
  },
  output: {
    path: "",
    filename: "",
    publicPath: ""
  },
  module: {},
  plugins: [],
  optimization: {},
  resolve: {
    modules: ["node_modules"],
    extensions: [".js", ".json", ".jsx", ".css"]
  }
};
```
#### Entry
entry 는 웹팩이 파일을 읽어들이기 시작하는 부분입니다. 웹팩 4 에서는 webpack.config.js 에 엔트리 포인트를 정의할 필요없이 ./src/index.js 가 기본값으로 설정되어있습니다.

##### Single Entry Syntax Usage: entry: string|Array<string>
```js
module.exports = {
  entry: "./path/to/my/entry/file.js"
};
```
##### Object Syntax

Usage: entry: {[entryChunkName: string]: string|Array<string>}
```js
entry: {
  app: './src/app.js',
  adminApp: './src/adminApp.js'
}
```
위와 같이 하면 app.js , adminApp.js 두 개가 생성됩니다. 결과물로 JS 를 여러 개 만들고 싶을 때 구분해주면 됩니다.

##### Output
output 설정 옵션은 웹팩에게 어떻게 파일을 작성할 지 알려주는 것 입니다. output 의 최소 속성은 output 파일에 사용될 filename 입니다. output 도 entry 와 마찬가지로 웹팩 4 에서는 output 의 기본값이 설정되어있습니다.
```js
module.exports = {
  output: {
    filename: "bundle.js"
  }
};
```
여러 개의 entry 포인트를 사용하거나 CommonsChunkPlugin 과 같은 플러그인을 사용할 때는 각 파일이 고유한 이름을 갖도록 subsititutions 를 사용해야 합니다.
```js
  entry: {
    app: './src/app.js',
    search: './src/search.js'
  },
  output: {
    filename: '[name].js',
    path: __dirname + '/dist'
  }
};
```
// ./dist/app.js, ./dist/search.js 생성한다. entry의 key로 사용된 이름으로 파일이 생성됩니다.
##### Loaders
로더는 는 모듈의 소스 코드를 변형해주는 기능을 합니다. 파일을 import 하거나 load할 때 파일을 사전 처리할 수 있습니다.

로더를 를 사용하는 방법에는 세 가지가 있습니다.

- Configuration: webpack.config.js 파일에 설정합니다.
- inline: import문을 사용합니다.
- CLI
###### Configuration
module.rules 를 사용하면 여러 로더를 지정할 수 있습니다. 로더는 오른쪽에서 왼쪽으로 evaluated/excuted 합니다. 아래의 예시에서는 sass-loader 를 시작으로 css-loader 그리고 마지막으로 style-loader 로 끝이 납니다.
```js
module.exports = {
  module: {
    rules: [
      {
        test: /\.css$/,
        use: [
          { loader: "style-loader" },
          {
            loader: "css-loader",
            options: {
              modules: true
            }
          },
          { loader: "sass-loader" }
        ]
      }
    ]
  }
};
```
###### Inline
import구문을 사용하여 loader 를 지정할 수 있습니다.
```js
import Styles from "style-loader!css-loader?modules!./styles.css";
```
###### CLI
CLI 를 통해 로더를 사용할 수 있습니다.
```
webpack --module-bind jade-loader --module-bind 'css=style-loader!css-loader'
```
##### Plugin
플러그인을 사용하면 효과적으로 번들링할 수 있습니다. 예를 들어 압축을 한다거나, 파일을 복사하는 등 다양한 플러그인을 사용하여 부수적인 작업을 할 수 있습니다.

플러그인은 arguments/options 를 받을 수 있습니다. new 인스턴스를 플러그인 속성에 전달해야 합니다.
```js
{
  plugins: [
    new webpack.ProgressPlugin(),
    new HtmlWebpackPlugin({ template: "./src/index.html" })
  ],
}
```