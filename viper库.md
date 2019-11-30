### viper
viper是一个开箱即用的配置库，很强大。

viper提供两种模式，
开箱即用实现原理：
``` go
var v *Viper
func init() {
  v = New()
}

func SetConfigName(v *Viper){
  return v.SetConfigName
}

func (v *Viper) SetConfigName(arg) {
  // 逻辑
}
```