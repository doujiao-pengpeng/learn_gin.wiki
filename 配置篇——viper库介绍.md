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

#### 2.5 环境变量

> viper对环境变量大小写敏感

viper有5种方法与环境变量交互：
- AutomaticEnv()
- BindEnv(string...) : error
- SetEnvPrefix(string)
- SetEnvKeyReplacer(string...) *strings.Replacer
- AllowEmptyEnv(bool)

viper通过`SetEnvPrefix`来确保环境变量是唯一的，`BindEnv`和`AutomaticEnv`都会使用这个前缀.

一般了解`AutomaticEnv()`即可。
``` go
viper.SetEnvPrefix("spf")
BindEnv("id")
os.Setenv("SPF_ID", "13")
id := Get("id") // 13
```

#### 2.6 viper和命令行参数Flags协作

viper支持命令行参数，尤其是，支持`Pflags`。

和`BindEnv()`一样，这个值不会在`BindEnv`的时候被设置，而是在访问获取它的时候才设置。这意味着你可以尽可能早地声明它，甚至在`init()`函数中。
``` go
pflag.Int("flagname", 1234, "help message for flagname")

pflag.Parse()
viper.BindPFlags(pflag.CommandLine)

i := viper.GetInt("flagname") // retrieve values from viper instead of pflag
```