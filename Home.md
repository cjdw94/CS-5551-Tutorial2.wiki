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

Here is the function that we used to get data from the server using JSON.
```sh
show() {
    this.http.get('https://api.wunderground.com/api/4bbbc25f4f5946dd/conditions/q/' + this.state + '/' + this.city + '.json')
      .subscribe((result) => {
        this.result = result;
        console.log(this.result);

      });
    this.http.get('https://api.wunderground.com/api/36b799dc821d5836/hourly/q/' + this.state + '/' + this.city + '.json')
      .subscribe((result2) => {
        this.result2 = result2;
        console.log(this.result2);
      });
  }
```
The main code to get the data from HTML looks like This:
```sh
$ {{result.current_observation.pressure_in}}
```
- Result: is a variable that we used for getting the data.
- current_observation.pressure_in: is the data that we called from the JSON file, and here we wanted to show the pressure.
# Results
![image1](https://raw.githubusercontent.com/cjdw94/CS-5551-Tutorial2/master/img/result1.JPG)
![image1](https://raw.githubusercontent.com/cjdw94/CS-5551-Tutorial2/master/img/result2.JPG)