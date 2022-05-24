# NeoBotCore
NeoBotCoreは少ないコード量で簡単にDiscord Botを開発できるようにするためのJava製フレームワークです。  
NeoBotCoreは単体で動作する機能を保有しており、モジュールを用いて機能を拡張して使用することができるようになっています。

### Examples:

```Java
public class ExampleModule extends NeoModule {

    @Override
    public void onLoad() {
        // ロードされたときに行う処理
    }

    @Override
    public void onEnable() {
        // 有効化されたときに行う処理
    }

    @Override
    public void onDisable() {
        // 無効化されたときに行う処理
    }
}
```

```Java
public class ExampleCommand extends CommandExecutor {

    public ExampleCommand(String name) {
        super(name);

        getOptions().add(new CommandValueOption(OptionType.STRING,
                "echo",
                "Makes the entered character string speak.",
                true,
                false));
    }

    @Override
    public void onInvoke(CommandContext context) {
        if (!context.getOptions().isEmpty()) {
            context.getResponseSender().sendMessage((String) context.getOptions().get("echo").getValue()).queue();
        }
    }

    @Override
    public String getDescription() {
        return "Makes the entered character string speak.";
    }
}
```

### More Examples

開発者が制作している音楽Botモジュールがあります。  
NeoBotCoreが有する多くの機能を使用して作られているためそちらを御覧ください。

[NeoJukePro](https://github.com/nafu-at/NeoJukePro/tree/module)

