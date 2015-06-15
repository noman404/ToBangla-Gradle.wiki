## Welcome to the ToBangla wiki!!
**Setup**

Add This project as Module and in your build.gradle add this line into dependencies     

compile project(':tobangla')


**Usage**

**Any EN-US to BN**
* ToBangla.getInstance().getDate("21/02/1952") returns ২১/০২/১৯৫২
* ToBangla.getInstance().getDay("Sunday") returns রবিবার
* ToBangla.getInstance().getTime("12:05:36") returns ১২:০৫:৩৬

**Those return currents in Bangla UTF-8**
* ToBangla.getInstance().getTodayDate()) 
* ToBangla.getInstance().getToday()
* ToBangla.getInstance().getCurrentTime()

* ToBangla.getInstance().getMonth(new SimpleDateFormat("MMMM").format(Calendar.getInstance().getTime())) returns current month name জানুয়ারি, মার্চ ...

* ToBangla.getInstance().getMonth("june")) returns জুন 

**Ordinal Indicator**

[_requires modes as input_] 

1. MODE_CALENDAR return ordinal Indicator as Calendar conversion ১লা, ২রা, ১৫ই 

2. MODE_NORMAL return ordinal Indicator as normal conversion ১ম, ২য়, ৬ষ্ঠ 

* ToBangla.getInstance().getOrdinalIndicator("1st", ToBangla.MODE_CALENDAR) returns ১লা 
* ToBangla.getInstance().getOrdinalIndicator("1st", ToBangla.MODE_NORMAL) returns ১ম

you can perform more complex stuff, like
* ToBangla.getInstance().getOrdinalIndicator("13th", ToBangla.MODE_CALENDAR) + " " + ToBangla.getInstance().getMonth("october") + ", " + ToBangla.getInstance().getNumber("1989") returns ১৩ই অক্টোবর, ১৯৮৯









