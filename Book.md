### When should this pattern be used? 

This pattern should be used when the user wants to **book an appointment** or service request with a council service. An example of this could be the following: booking a school trip, having a pest control treatment done, booking a taxi driver knowledge test.

### What does this pattern consist of?

An **interactive calendar** date picker with a **time selection** feature (when needed) for users to book with ease using the Stockpot council website. It includes the ability to tab between time slots through morning and afternoon. The calendar component can also be used in any forms that require the user to select a date (within reason, for example **avoid** using this component for **memorable dates**). 


> ### Examples

![image](https://user-images.githubusercontent.com/60506937/73725976-770ea800-4726-11ea-92b6-dffc1bcfbd3a.png) 
![image](https://user-images.githubusercontent.com/60506937/73726894-492a6300-4728-11ea-8a2b-4a64493902d9.png)
![image](https://user-images.githubusercontent.com/60506937/73726965-70813000-4728-11ea-91d6-edd69253dacc.png)

> ### Flow 
![image](https://user-images.githubusercontent.com/60506937/73742698-e7c4bd00-4744-11ea-9a7a-bbc787875fbc.png)

***


## Implementing the pattern 



> ### Development and coding
~~~ 
<h1>CSS Calendar</h1>
<div class="month">      
 <ul>
   <li class="prev">&#10094;</li>
   <li class="next">&#10095;</li>
   <li>
     August<br>
     <span style="font-size:18px">2017</span>
   </li>
 </ul>
</div>
<ul class="weekdays">
 <li>Mo</li>
 <li>Tu</li>
 <li>We</li>
 <li>Th</li>
 <li>Fr</li>
 <li>Sa</li>
 <li>Su</li>
</ul>
<ul class="days">  
 <li>1</li>
 <li>2</li>
 <li>3</li>
 <li>4</li>
 <li>5</li>
 <li>6</li>
 <li>7</li>
 <li>8</li>
 <li>9</li>
 <li><span class="active">10</span></li>
 <li>11</li>
 <li>12</li>
 <li>13</li>
</ul>

~~~

***


> ### Content

There are three different scenarios in which IAG is needed to accompany the calendar dependent on the context and journey the user has taken.

**Example 1:**

> ![image](https://user-images.githubusercontent.com/60506937/73740466-286e0780-4740-11ea-96db-6b20c17d4c07.png) 

This example is **service specific** and would only show if the user doesn't have the **capability** to select a time due to service choosing it for them. 

**Example 2:**

> ![image](https://user-images.githubusercontent.com/60506937/73740492-36bc2380-4740-11ea-87ef-64f18d2d9872.png)

This IAG would only be shown on the morning/afternoon **tabs** dependent on which no longer have any **available appointments**.

**Example 3:**

> ![image](https://user-images.githubusercontent.com/60506937/73740525-43407c00-4740-11ea-9122-f1399791bc31.png)

This IAG would be shown when the **next available** appointment is further than **3 months in advance**; reassuring the user as to why the calendar has jumped from today's date due to availability. 

***

> ### Design rules

* Calendar format
* User can select a date  
* Automatically shows next available appointment   
* Cannot show more than a year in advance   
* Will separate dates between AM and PM
* Unavailable dates are greyed out
* Does not show unavailable appointments 
* Option to not show specific times  
* No limit on number of appointments per day 
* Will only show one day’s appointments at a time   
* Cannot create a re-occurring appointment


> ### End points

* **Success page**

> ![image](https://user-images.githubusercontent.com/60506937/73742886-50ac3500-4745-11ea-8d9d-95e8fb42b57b.png)

* **No available appointments**

> ![image](https://user-images.githubusercontent.com/60506937/73740559-4e93a780-4740-11ea-9717-cb0791b94024.png)

**Disabled states**

> ![image](https://user-images.githubusercontent.com/60506937/73746663-a1279080-474d-11ea-814c-50b6e2abccc0.png)

When a date has **no availability**, it will be disabled so that the user cannot select that date.

> ![image](https://user-images.githubusercontent.com/60506937/73746754-d7fda680-474d-11ea-9130-d42542291ddc.png)

When the booking system has reached it's **limit** of dates it can show, the **chevron** to go to the next month will be **removed** so that the user **cannot proceed** to months which have yet been assigned appointments. 

***


**<a class="link-gray-dark"  href="#url">Service Rules </a>**


### Related patterns
* **<a class="link-gray-dark"  href="#url"> Check </a>**
* **<a class="link-gray-dark"  href="#url"> Success page </a>**
* **<a class="link-gray-dark"  href="#url"> Pay </a>**

## <a class="n" href="https://github.com/EmmaJem/Design-Pattern-Library/wiki/Book-Research"> Research into 'Book'</a>