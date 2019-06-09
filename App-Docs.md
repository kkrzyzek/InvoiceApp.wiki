# InvoiceApp ver1.0

PPES Project - invoicing app for taxi drivers<br>
**[How to build&run app](https://developer.android.com/studio/run)**


## About
**App functionalities:<br>**
* creating default seller<br>
* invoicing<br>
* invoices list - ability to delete invoice<br>
* export to .pdf<br>

### Screenshots
<p float="left">
<img src="https://github.com/kkrzyzek/InvoiceApp/blob/master/Screenshot_2019-05-19-22-45-42-228_com.example.invoiceapp.png" width="300"/>
<img src="https://github.com/kkrzyzek/InvoiceApp/blob/master/Screenshot_2019-05-19-22-46-30-104_com.example.invoiceapp.png" width="300"/>
<img src="https://github.com/kkrzyzek/InvoiceApp/blob/master/Screenshot_2019-05-19-22-46-50-035_com.example.invoiceapp.png" width="300"/>
<img src="https://github.com/kkrzyzek/InvoiceApp/blob/master/Screenshot_2019-05-19-22-47-49-589_com.example.invoiceapp.png" width="300"/>
<img src="https://github.com/kkrzyzek/InvoiceApp/blob/master/Screenshot_2019-05-19-22-47-54-492_com.example.invoiceapp.png" width="300"/>
<img src="https://github.com/kkrzyzek/InvoiceApp/blob/master/Screenshot_2019-05-19-22-48-22-655_com.google.android.apps.docs.png" width="300"/>
</p>

## Libraries

* [iText](https://github.com/itext) - pdf generation
* [OrmLite](http://ormlite.com/) - data persistence (local SQLite DB)

##
* Gradle 3.3.1 - build tools 
*  android {<br>
    compileSdkVersion 28<br>
    defaultConfig {<br>
        applicationId "com.example.invoiceapp"<br>
        minSdkVersion 15<br>
        targetSdkVersion 28<br>
        versionCode 1<br>
        versionName "1.0"<br>
        testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"<br>
    }
## License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/kkrzyzek/MarketApp/blob/master/LICENSE) file for details.
All graphics used in the  MarketApp application are labeled for reuse.
