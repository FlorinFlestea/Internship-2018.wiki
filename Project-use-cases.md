
<ol>
<li>
<h3>User registration</h3>
<ol>
<li>
<div>Any user can register into the system by providing a valid email, a name and a desired password. The email will be used later as part of the login process;</div></li>
<li>
<div>After registration, the user should receive a confirmation email which also contains an URL to the account activation page. After accessing the URL, a page will be displayed and the user is informed that the account was activated and now he can login into the system.</div></li></ol></li>
<li>
<h3>Login</h3>
<ol>
<li>
<div>Any user must first login in order to access any application features. A login is successful by&nbsp;supplying&nbsp;a valid email and password. The account must be activated in order for the user to be able to authenticate;</div></li>
<li>
<div>If the session expires the user has to login again;</div></li>
<li>
<div>If an unauthenticated user tries to access a feature by URL (aka bookmark), he will need to authenticate before being redirected to the accessed feature.</div></li></ol></li>
<li>
<h3>Logout</h3>
<ol>
<li>
<div>An authenticated user has to be able to logout at any time he wants.</div></li></ol></li>
<li>
<h3>Register new business trip</h3>
<ol>
<li>
<div>An authenticated user can register a new business trip request by accessing the Business Trip Registration Page. Here he has to provide following data:</div>
<ol>
<li><strong>Area</strong><em>&nbsp;- selected from a list of possibles areas (the list will be provided);</em></li>
<li><strong>PM name</strong><em>&nbsp;- the name of a PM;</em></li>
<li><strong>Interval&nbsp;</strong><em>- two dates (starting and ending date of the business trip);</em></li>
<li><strong>Clien</strong>t<em>&nbsp;- the name of the client;</em></li>
<li><strong>Project name from EBS</strong><em>&nbsp;- OPTIONAL;</em></li>
<li><strong>Project number from EBS</strong>&nbsp;- this should be alphanumeric;</li>
<li><strong>Task name from EBS</strong><em>&nbsp;- OPTIONAL;</em></li>
<li><strong>Task number from EBS</strong>&nbsp;- this should be alphanumeric;</li>
<li><strong>Client Location</strong><em>&nbsp;- destination for the business trip;</em></li>
<li><strong>Leaving from</strong><em>&nbsp;- departure location;</em></li>
<li><strong>Mean of transportation</strong><em>&nbsp;- personal car or free text;</em></li>
<li><strong>Need of phone</strong><em>&nbsp;- can be a checkbox;</em></li>
<li><strong>Need of bank card</strong><em>&nbsp;- can be a checkbox;</em></li>
<li><strong>Accommodation -</strong>&nbsp;<em>free text;</em></li>
<li><strong>Anything else to consider important</strong><em>&nbsp;- free text.</em></li></ol></li>
<li>After registering a business trip, the user is redirected to a page where where he can see all the business trips he registered so far;</li>
<li>After registering a business trip, an email it is sent to a configured email. The email should contain all the info above and an URL from where the receiver (aka Business Trip Operator) can set the status of the business trip (accepted/rejected).</li></ol></li>
<li>
<h3>View my business trips</h3>
<ol>
<li>
<div>An authenticated user can access a page from here he can see a report with all the business trips he registered. The business trips will be sorted by date in descending order. The report should have at least the following header:</div>
<ol>
<li>
<div>Location;</div></li>
<li>
<div>Starting date;</div></li>
<li>
<div>Ending date;</div></li>
<li>
<div>Accommodation;</div></li>
<li>
<div>Status<em>&nbsp;- pending/accepted/rejected;</em></div></li>
<li>
<div>Action - button for canceling the request.</div></li></ol></li></ol></li>
<li>
<div><strong>Cancel a business trip request</strong></div>
<ol>
<li>
<p>A registered business trip can be cancelled at any time. This can be accomplished from the page which displays the registered business trips for the authenticated user;</p></li>
<li>
<p>After cancellation an email it is sent to a configured email, informing the receiver (aka&nbsp;Business Trip Operator)&nbsp;about this action.</p></li></ol></li>
<li>
<h3>Search for other business trips</h3>
<ol>
<li>
<p>All business trips are centralized for all user. Any user can search for any business trip by providing different criteria: time interval, location, mean of transportation;&nbsp;</p></li>
<li>
<p>The results should be displayed in a report which offer following info:</p>
<ol>
<li>
<p>Starting date;</p></li>
<li>
<p>Location;</p></li>
<li>
<p>Person;</p></li>
<li>
<p>Mean of transportation;</p></li>
<li>
<p>Accommodation.</p></li></ol></li></ol></li></ol>