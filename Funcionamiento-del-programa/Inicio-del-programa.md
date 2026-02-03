El punto de arranque del programa esta en la clase `App`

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

## Método `RunSaver()`

Método encargado de cargar la clase `MainWindows` y mostrar el UI del protector de pantalla en primer plano.

```c#
private void RunSaver()
{
   var saver = new MainWindow();
   saver.Show();
}
```

## Método `LaunchConfig()`

Método que tiene la tarea de mostrar una mensaje emergente al usuario cuando intenta acceder desde el panel de configuración de protector de pantalla de Windows. El método puede que tenga nuevas implementaciones en actualizaciones futuras.

```c#
private void LaunchConfig()
{

    MessageBox.Show("This screensaver has no options that you can set yet.", "No options", MessageBoxButton.OK, MessageBoxImage.Information);
    this.Shutdown();

}

```

## Método `Saver_Closing()`

Método desencadenado cuando la ventana principal del programa ha sido cerrada. Tiene la tarea de terminar completamente con el proceso del programa asi evitando que este se quede como un proceso huérfano ocupando espacio en memoria.

```c#
private void Saver_Closing(object? sender, EventArgs e)
{
    this.Shutdown();
}
```

## Método `Preview()`

Método encargado de mostrar una vista previa en el HWND proporcionado en los `args` . El método confirma que reciba 2 argumentos: uno es el desencadenador `/c` de la línea de comandos y el otro es el HWND.

Una vez separados los argumentos y extraído el HWND se carga el `PreviewHandle` y se le pasa como parámetro y se muestra la vista previa.

```c#
private void Preview(string[] args)
{

    if (args.Length < 2)
        return;

    if (!IntPtr.TryParse(args[1], out var previewHandle))
        return;

    var previewWindow = new PreviewWindow(previewHandle);
    previewWindow.Show();

}

```

## Método `OnStartup()`

Método del ciclo de vida del programa, este es llamado automáticamente siempre que es ejecutado el programa por primera vez. Este metodo recibe argumentos de línea de comandos, ej. `C:\Windows\System32\XScreensaver.scr /c`

El programa recibe los siguientes argumentos en la línea de comandos:

| Argumento | Descripción |
| --------- | ----------- |
| `/c` | Lanza el panel de configuración  |
| `/s` | Lanza el protector de pantalla   |
| `/p [HWND]` | Muestra la vista previa del protector de pantalla en UI del panel de configuración de protector de pantalla de Windows  |

### Funcionamiento

Al entrar al metodo se invoca primero `base.OnStartup(e)`, despues si este no recibe argumentos, lanzara la ventana de configuracion.

Si recibe parametros, comprueba si el primero es `/c`, de ser asi lanzara la ventana de configuracion.

Posteriormente si el parametro decibido no es `/c` entonces por medio de un selector determinara si es alguno de los otros argumentos compatibles lanzando sus respectivas tareas.

En caso de que haya recibido un argumento incorrecto, que no este en la lista de argumentos, lanzara como alternativa la ventana de configuracion.

```c#
protected override void OnStartup(StartupEventArgs e)
{
    base.OnStartup(e);

    if (e.Args.Length == 0)
    {
        LaunchConfig();
        return;
    }

    if (e.Args[0].ToLower().Contains("/c"))
    {
        LaunchConfig();
        return;
    }
    
    else
        switch (e.Args[0].ToLower())
        {
            case "/s":
                RunSaver();
                break;

            case "/p":
                Preview(e.Args);
                break;

            default:
                LaunchConfig();
                break;
        }
}
```

## App.xaml

En el `xaml` se establece el `ShutdownMode` como `OnMainWindowClose` . Asi el programa se terminara completamente cuando la ventana principal sea cerrada por el usuario.

```xaml
<Application x:Class="Screensaver.App"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:local="clr-namespace:Screensaver"
             ShutdownMode="OnMainWindowClose">
    <Application.Resources>
         
    </Application.Resources>
</Application>
```
