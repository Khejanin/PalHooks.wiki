IMPORTANT:
Your lua script needs to include the HooksCore script, like this:

`local success, hooksCore = pcall(require, "Mods\\PHooksCore\\Scripts\\main")`

Define hooks using UE4SS using functions such as NotifyOnNewObject  or RegisterHook.
Here are examples of each, once for when a Pal spawns and once when a Pal is captured successfully:

```
local success, hooksCore = pcall(require, "Mods\\PHooksCore\\Scripts\\main")

﻿NotifyOnNewObject("/Game/Pal/Blueprint/Character/Monster/BP_MonsterBase.BP_MonsterBase_C", function(Pal)
    DoAllMods(function (Mod)
        local PHPalSpawn = Mod.PHPalSpawn
        if PHPalSpawn:IsValid() then
            Mod:PHPalSpawn(Pal)
        end
    end)
end)

RegisterHook("/Game/Pal/Blueprint/Weapon/Other/NewPalSphere/BP_PalSphere_Body.BP_PalSphere_Body_C:CaptureSuccessEvent", function(self)
    DoAllMods(function (Mod)
        local PHPalCaptureSuccess = Mod.PHPalCaptureSuccess
        if PHPalCaptureSuccess:IsValid() then
            Mod:PHPalCaptureSuccess()
        end
    end)
end)
```

# Blueprint Side
In your Blueprint you only need to create a Custom Event that will then be called by the Hooks above
![image](https://github.com/Khejanin/PalHooks/assets/29387423/f8ee9247-52a0-4cd8-9bb5-5187b7bb408f)