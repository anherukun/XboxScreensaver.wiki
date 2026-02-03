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

## Método ```RunSaver()```

Método encargado de cargar la clase ```MainWindows``` y mostrar el UI del protector de pantalla en primer plano.

```c#
private void RunSaver()
{
   var saver = new MainWindow();
   saver.Show();
}
```

## Método ```LaunchConfig()```

Método que tiene la tarea de mostrar una mensaje emergente al usuario cuando intenta acceder desde el panel de configuración de protector de pantalla de Windows. El método puede que tenga nuevas implementaciones en actualizaciones futuras.

```c#
private void LaunchConfig()
{
    MessageBox.Show("This screensaver has no options that you can set yet.", "No options", MessageBoxButton.OK, MessageBoxImage.Information);
    this.Shutdown();
}
```

## Método ```Saver_Closing()```

Método desencadenado cuando la ventana principal del programa ha sido cerrada. Tiene la tarea de terminar completamente con el proceso del programa asi evitando que este se quede como un proceso huérfano ocupando espacio en memoria.

```c#
private void Saver_Closing(object? sender, EventArgs e)
{
    this.Shutdown();
}
```