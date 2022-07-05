+ Normal specter

```go
import (
    "log"
    "github.com/phuongaz/easyspecter/specter"
)

l := log.Default()

spt := specter.SpecterNormal{
    Specter:  specter.Specter{
		Log:     l,
		Address: "0.0.0.0:19132",
            }
    Name: "EasySpecter",
}
_, _ := spt.Login()
```

+ Xbox specter
```go
import (
    "log"
    "github.com/phuongaz/easyspecter/specter"
    "github.com/phuongaz/easyspecter/xbl"
)

l:= log.Default()
if err := xbl.InitializeToken(l); err != nil {
	l.Println("Error: ", err)
}

spt := specter.SpecterXbox{
    Specter:  specter.Specter{
		Log:     l,
		Address: "0.0.0.0:19132",
            }
}
_, _ := spt.Login()
```