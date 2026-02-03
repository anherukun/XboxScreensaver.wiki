# Inicio del programa

El punto de arranque del programa esta en la clase ```App```

```C#
 public partial class App : Application
    {
        private void RunSaver()
        {
            //...
        }

        private void LaunchConfig()
        {
            //...
        }

        private void Saver_Closing(object? sender, EventArgs e)
        {
            //...
        }

        private void Preview(string[] args)
        {
            //...
        }

        protected override void OnStartup(StartupEventArgs e)
        {
            base.OnStartup(e);

            //...
        }
    }
```

## Metodo ```RunSaver()```

```c#
private void RunSaver()
        {
            var saver = new MainWindow();
            //this.MainWindow = saver;

            saver.Show();
            //saver.Closing += Saver_Closing;
        }
```