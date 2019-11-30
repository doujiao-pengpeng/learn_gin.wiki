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
