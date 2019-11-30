## viper
viper是一个开箱即用的配置库，很强大。

### 1. 使用
viper提供两种模式：开箱即用（一个应用一个单一配置库；单例模式），自定义实例化（多个）
#### 1.1 开箱即用
``` go
import "github.com/spf13/viper"
viper.SetConfigName("xxx")
```

开箱即用实现原理(相当于在内部维护了一个实例）：
``` go
var v *Viper
func init() { // 在import的时候会自动调用，详情可了解go init函数
  v = New()
}

func SetConfigName(v *Viper){
  return v.SetConfigName
}

func (v *Viper) SetConfigName(arg) {
  // 逻辑
}
```

#### 1.2 多实例
``` go
x := viper.New()
y := viper.New()
x.SetConfigName()
y.SetConfigName()
```

### 2. 将值塞到viper中

#### 2.1 设置默认值
``` go
viper.SetDefault("appName", "test")
viper.SetDefault("mysql", map[string]string{"host":"xxxx", "port": 8080}
```

#### 2.2 从配置文件读取
首先需要告诉viper从哪寻找配置文件，之前支持配置多个寻找路径，但是一个viper实例仅仅能读一个配置文件内容，支持多种配置文件格式。同时viper没有设置任何默认查找路径，需要应用程序自己指定。

下面是一个viper如何查找和读取一个配置文件的例子：
``` go
viper.SetConfigName("config") // 配置文件名，注意没有扩展名
viper.AddConfigPath("./config/") 
viper.AddConfigPath(".")   // 可以添加多个查找路径

err := viper.ReadInConfig()
if err != nil {
    panic(fmt.Errorf("Fatal error config file: %s \n", err))
}

// 或者指定更详细的错误
if err := viper.ReadInConfig(); err != nil {
    if _, ok := err.(viper.ConfigFileNotFoundError); ok {
        // Config file not found; ignore error if desired
    } else {
        // Config file was found but another error was produced
    }
}

// Config file found and successfully parsed
```