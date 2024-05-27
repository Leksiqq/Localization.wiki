### Console application

Source: [ConsoleApp1](../tree/master/Demo/ConsoleApp1).

Let's build a console application with the functionality described in the article [Localization in .NET](https://learn.microsoft.com/en-en/dotnet/core/extensions/localization), using the **Net.Leksi.Localization* library *.

![2024-05-27_13-07-01](https://github.com/Leksiqq/Localization/assets/103742789/9609e1fc-1603-48b2-8a0e-d674968ce426)

* Fill in the resource files:

[Messages.resx](../tree/master/Demo/ConsoleApp1/Resources/Messages.resx)

![2024-05-27_15-06-07](https://github.com/Leksiqq/Localization/assets/103742789/a4abcda2-7eb2-4d69-994a-09aa80a5c220)

[Messages.sr-Cyrl-RS.resx](../tree/master/Demo/ConsoleApp1/Resources/Messages.sr-Cyrl-RS.resx)

![2024-05-27_15-06-40](https://github.com/Leksiqq/Localization/assets/103742789/014f8281-ace3-4dc7-b0d1-3a8aedb1557d)

[Messages.sr-Latn.resx](../tree/master/Demo/ConsoleApp1/Resources/Messages.sr-Latn.resx)

![2024-05-27_15-07-01](https://github.com/Leksiqq/Localization/assets/103742789/749bf249-05be-453f-acde-b40dd7a835ca)

* Let's create the `MessageService` class without first associating it with resources (without the `ResourcePlaceAttribute` attribute for the purpose of studying the behavior). 

[MessageService.cs](../tree/master/Demo/ConsoleApp1/MessageService.cs)

![2024-05-27_15-09-10](https://github.com/Leksiqq/Localization/assets/103742789/d737f578-09a5-4804-94e6-81c647d44b1b)

* Let's create a file of top-level operators with application logic:

[Program.cs](../tree/master/Demo/ConsoleApp1/Program.cs)

![2024-05-27_15-16-14](https://github.com/Leksiqq/Localization/assets/103742789/a0057766-3a1d-4837-abd7-0622bce50715)

Please note that here we are not changing the culture of the thread, but assigning the value of the `Culture` property of the localizer object, but it was possible to change the culture of the thread instead; this does not affect the operation of the localizer.

* Let's compile and run the program with different parameters:

![2024-05-27_15-23-16](https://github.com/Leksiqq/Localization/assets/103742789/fe71c0b4-451f-476d-9950-a006d01ea378)

In all cases, we received key values in square brackets because we did not bind resources. 

* Add a `ResourcePlaceAttribute` attribute with an empty string instead of the base name of the resource manager:

[MessageService.cs](../tree/master/Demo/ConsoleApp1/MessageService.cs)

![2024-05-27_15-28-16](https://github.com/Leksiqq/Localization/assets/103742789/51f50f82-23ca-46dd-a067-4ddfecf2bfc1)

* Let's compile and run the program again:

![2024-05-27_15-32-57](https://github.com/Leksiqq/Localization/assets/103742789/ff438643-4d6a-41ce-8e7d-1dcabbba0241)This time we received an exception, but it prompted us , what base name to substitute without understanding namespaces and project folders.

* Add the `ResourcePlaceAttribute` attribute with the found base name:

[MessageService.cs](../tree/master/Demo/ConsoleApp1/MessageService.cs)

![image](https://github.com/Leksiqq/Localization/assets/103742789/5ad8f10a-5870-44fe-b123-0ec11023fe14)

* And for the third time we compile and run the program:

![image](https://github.com/Leksiqq/Localization/assets/103742789/674177c3-4079-48a2-b6a0-60a17bc48cc3)

As we see, everything is as described in the article.

### WPF Application

Source: [WpfApp1](../tree/master/Demo/WpfApp1).

* Let's create a WPF (Microsoft) application using a template.
* Add a link to the `ConsoleApp1` project described above.
* Let's create several resource files with the base name `Resource1`.

[Resource1.resx](../tree/master/Demo/WpfApp1/Resources/Resource1.resx)

![2024-05-27_16-36-21](https://github.com/Leksiqq/Localization/assets/103742789/1ad5b27f-ebee-4cbb-b311-5ec88ab332c7)

[Resource1.fr.resx](../tree/master/Demo/WpfApp1/Resources/Resource1.fr.resx)

![image](https://github.com/Leksiqq/Localization/assets/103742789/4768992b-ae49-4302-83a8-f9d5c03baadd)

[Resource1.fr-CA.resx](../tree/master/Demo/WpfApp1/Resources/Resource1.fr-CA.resx)

![2024-05-27_16-35-41](https://github.com/Leksiqq/Localization/assets/103742789/b955b6d2-69b3-40b2-9b2e-ef858cb06688)

[Resource1.sr-Cyrl.resx](../tree/master/Demo/WpfApp1/Resources/Resource1.sr-Cyrl.resx)

![2024-05-27_16-37-09](https://github.com/Leksiqq/Localization/assets/103742789/87202edf-9d19-4e18-bf58-7d63bffb2585)

[Resource1.sr-Latn.resx](../tree/master/Demo/WpfApp1/Resources/Resource1.sr-Latn.resx)

![2024-05-27_16-37-46](https://github.com/Leksiqq/Localization/assets/103742789/4e82d966-a699-4904-9765-4e54ad804b10)

![2024-05-27_15-50-30](https://github.com/Leksiqq/Localization/assets/103742789/4271af87-4524-400b-9cc5-15f01bacc614)

* Add a class `MyMessageService` inheriting from `ConsoleApp1.MessageService` and associate it with resources:

[MyMessageService.cs](../tree/master/Demo/WpfApp1/MyMessageService.cs)

![2024-05-27_15-57-41](https://github.com/Leksiqq/Localization/assets/103742789/e8bb5a1b-e821-4da5-b8e1-be3b1e5bbe1b)

This class has added the `MainWindowTitle` property, which will return the window title in the context of the selected culture.

* Let's addclass `Program` to customize the launch of the application: 

[Program.cs](../tree/master/Demo/WpfApp1/Program.cs)

![2024-05-27_16-01-40](https://github.com/Leksiqq/Localization/assets/103742789/26481208-3b85-4e47-b87e-1ecdda3414ed)

Here we configure dependency injection, adding an instance of the `MyMessageService` localizer (line 21) to the WPF application resources so that we can easily access it in the future from parts of the code where it is difficult to obtain host services. On line 22 we start the application with `MainWindow` as the main window.

* Let's change the project file to change the launched object:

[WpfApp1.csproj](../tree/master/Demo/WpfApp1/WpfApp1.csproj)

![2024-05-27_16-22-11](https://github.com/Leksiqq/Localization/assets/103742789/b108cf06-de34-4b49-8201-58e4b69a7fe4)


* Let's add the `MessageServiceMarkup` class - a Xaml markup extension that allows you to get a localizer directly in the markup.

[MessageServiceMarkup.cs](../tree/master/Demo/WpfApp1/MessageServiceMarkup.cs)

![2024-05-27_16-08-51](https://github.com/Leksiqq/Localization/assets/103742789/858694ab-bcfa-46c5-8320-25a372e32b1e)

* Mark up `MainWindow.xaml`:

[MainWindow.xaml](../tree/master/Demo/WpfApp1/MainWindow.xaml)

![2024-05-27_16-14-02](https://github.com/Leksiqq/Localization/assets/103742789/c1f597e3-0961-4b4b-a6b0-66e59389439f)

Here we use the `MainWindowTitle` and `GreetingMessage` properties directly in the markup:

`Title="{Binding MainWindowTitle, Source={local:MessageServiceMarkup}}"`

`Text="{Binding GreetingMessage, Source={local:MessageServiceMarkup}}"`

* Add the necessary code to `MainWindow.xaml.cs`:

[MainWindow.xaml.cs](../tree/master/Demo/WpfApp1/MainWindow.xaml.cs)

![2024-05-27_16-19-16](https://github.com/Leksiqq/Localization/assets/103742789/1efd5535-428f-42d6-a2e9-ce4bd8e7c80b)

We fill the source of `ListBox` elements with a certain number of cultures, write a handler for the culture selection event, in which we change the culture of the localizer:
````
     private void CulturesList_SelectionChanged(
         object sender, System.Windows.Controls.SelectionChangedEventArgs e
     )
     {
         MyMessageService messageService = 
             (Application.Current.Resources["MessageService"] as MyMessageService)!;
         messageService.Culture = CulturesList.SelectedItem as CultureInfo;
     }
````
* Let's compile and run the application. When you select a crop in the list, the inscriptions change: 

![2024-05-27_16-43-09](https://github.com/Leksiqq/Localization/assets/103742789/e90c85d6-c66e-4b7d-9876-44ff8ea90c5f)
![2024-05-27_16-43-24](https://github.com/Leksiqq/Localization/assets/103742789/40eeb516-b542-468a-a1f4-ff1b7f3d3af1)
![2024-05-27_16-43-40](https://github.com/Leksiqq/Localization/assets/103742789/63138272-4dc0-4e6f-8614-c0b1bc979574)
![2024-05-27_16-43-52](https://github.com/Leksiqq/Localization/assets/103742789/526f9e3c-cf73-47fd-81c7-3b4335246abb)
![2024-05-27_16-44-04](https://github.com/Leksiqq/Localization/assets/103742789/4b3b87ec-52a5-48d5-b86e-e1180cbcee62)
![2024-05-27_16-44-21](https://github.com/Leksiqq/Localization/assets/103742789/01dc0d04-b192-4df3-adeb-dc0db2032b29)
![2024-05-27_16-44-37](https://github.com/Leksiqq/Localization/assets/103742789/6a448eb3-be28-4301-b4b9-79d058ce6d0b)
![2024-05-27_16-44-49](https://github.com/Leksiqq/Localization/assets/103742789/a2f14562-8b12-4614-8c77-7df688fbc361)

**Previously:** ([ResourceInfo](ResourceInfo-en)) **Start:**([Overview](Overview))