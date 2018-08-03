# entry

入口文件地址，默认为`src/bootstrap.js`，可以采用数组或者对象的形式配置，更多配置请参考[Webpack#entry](https://webpack.js.org/concepts/#entry)

		 dpack.set('entry': [path.resolve(process.cwd(), 'src/bootstrap.js')])

注意，我们默认在entry中加入了webpack hot middleware，无须重复加入