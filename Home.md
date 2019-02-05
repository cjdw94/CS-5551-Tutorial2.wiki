# Students Information

| Name | Class ID | Email |
| :------: | :------: | :------: |
| Corey Doss    | 8 | cjdw94@mail.umkc.edu |
| Khalid Dhabbah| 6 | kmdk2t@mail.umkc.edu |

# Introduction
For this lab assignment, we were tasked to create a single page to show the state and city name, and then display the weather and forecast details. We have been given references, which are JSON files in order to get the data from it. JSON file is JavaScript Object Notation which is used to get data from a server and display it in the browser.
First, we had to import HttpClientModule as a module in app.module.ts so that we could do some requests with the HttpClient library. Using this code:
```sh
import {HttpClientModule} from '@angular/common/http';
```
and add it to @NgModule
```sh
@NgModule({
  imports:      [ BrowserModule, FormsModule, HttpClientModule ],
  declarations: [ AppComponent, HelloComponent ],
  bootstrap:    [ AppComponent ]
})
```
as it is shown in the next image:
![image1](https://raw.githubusercontent.com/cjdw94/CS-5551-Tutorial2/master/img/3.JPG) 

Then we added the component HttpClient in app.component.ts.
```sh
$ import {HttpClient} from '@angular/common/http';
```
![image1](https://raw.githubusercontent.com/cjdw94/CS-5551-Tutorial2/master/img/1-1.JPG)

# Source Code

# Results
![image1](https://raw.githubusercontent.com/cjdw94/CS-5551-Tutorial2/master/img/result1.JPG)
![image1](https://raw.githubusercontent.com/cjdw94/CS-5551-Tutorial2/master/img/result2.JPG)