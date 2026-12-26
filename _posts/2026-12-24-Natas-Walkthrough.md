## Natas Walkthrough: Levels 0 to 4

**Table of contents**

- [Natas 0](#natas-0)
- [Natas 1](#natas-1)
- [Natas 2](#natas-2)
- [Natas 3](#natas-3)
- [Natas 4](#natas-4)
- [Natas 5](#natas-5)
- [Natas 6](#natas-6)
- [Natas 7](#natas-7)
- [Natas 8](#natas-8)
- [Natas 9](#natas-9)
- [Natas 10](#natas-10)
- [Natas 11](#natas-11)
---

### Natas 0

*Posted: 2026-12-22*

As the great Mario once said- "Here we go!"

<img width="667" height="167" alt="image" src="https://github.com/user-attachments/assets/64278dcd-d93c-4032-9a0c-f3e189037cf4" />

we got an empty page with a message that the password is hidden somewhere here so obviously we're gonna inspect it with ctrl+shift+i

<img width="522" height="272" alt="image" src="https://github.com/user-attachments/assets/7d5db9a6-16aa-4bc9-844e-203426db6d09" />

and we can see a comment with the password for natas 1. ezpz.

<img alt="image" src="https://github.com/user-attachments/assets/a9671f61-909e-4440-9ad3-74ec96fe4479" class="breakout-img" />

---

### Natas 1

*Posted: 2026-12-22*

This time right clicking is disabled, but we used the keyboard shortcut anyway.

<img width="624" height="154" alt="image" src="https://github.com/user-attachments/assets/e5c2cab1-0361-4383-a2c0-d1e0644d2204" />

one ctrl+shift+i later:

<img width="458" height="314" alt="image" src="https://github.com/user-attachments/assets/0858c70f-affc-4596-8426-eb299dfdd576" />

The password is:
vsDOxoXyq3wckCP1ZmTZ71ngIA606odB

<img alt="image" src="https://github.com/user-attachments/assets/d8ac754f-4c82-42d7-a26d-d3dfc89eb24e" class="breakout-img" />

---

### Natas 2

*Posted: 2026-12-22*

Now the message says there's nothing on this page:

<img width="618" height="137" alt="image" src="https://github.com/user-attachments/assets/4e7085a0-be3d-4e37-9c13-6bc87c0906ae" />

we don't believe it obviously so we inspect again. this time we can see that there's a picture of a single pixel in the page, taken from a url that navigates to a files folder in the website:

<img width="579" height="269" alt="image" src="https://github.com/user-attachments/assets/a22574bf-fa7f-4866-88d3-de0fe931dc1c" />

could be interesting. So we try accessing the files folder by using the pixel's url and removing the specific file from the end:
http://natas2.natas.labs.overthewire.org/files/

and this way we access the files folder which contains an interesting txt file:

<img width="527" height="267" alt="image" src="https://github.com/user-attachments/assets/35f88445-b587-4edb-87f1-8310f4134260" />

the file contains the following:

<img width="308" height="132" alt="image" src="https://github.com/user-attachments/assets/f03e6d49-433f-45cc-8f34-0ef47bfe6301" />

but we're only interested in one of these users. natas3.

The password is:
K30JrSRHzjxq3paUQuwozY4MNvmNFyhI

---

### Natas 3

*Posted: 2026-12-22*

once again the same message

<img width="616" height="135" alt="image" src="https://github.com/user-attachments/assets/ba6c83f6-4a92-4263-b557-7062271b6d23" />

once again we inspect and this time we can see a comment

<img width="586" height="272" alt="image" src="https://github.com/user-attachments/assets/9a1c4181-f026-4334-982b-825aa88e5ba1" />

a bit weird but ok....
after being stuck for a few hours i asked gemini for a clue :( and it kinda revealed the answer- robots.txt

its a "secret" page that tells search engines which pages they shouldn't index suggest as a search result online. I tried accessing this page on our site:

<img width="471" height="139" alt="image" src="https://github.com/user-attachments/assets/dbf96e98-8434-4a78-bc1f-75462b85e636" />

and we can see there's an actual secret page. we'll try accessing it:

<img width="548" height="280" alt="image" src="https://github.com/user-attachments/assets/00f0ee89-7471-49a7-be04-929d7c4e5542" />

and again its a folder with a users file. this time it only contains one entry:
natas4:JDrPnuZAKyl6MkiqQGFIddrqpvgOASth

the password is:
JDrPnuZAKyl6MkiqQGFIddrqpvgOASth

---

### Natas 4

*Posted: 2026-12-23*

This time when we enter the site we gett a new message:

<img width="621" height="173" alt="image" src="https://github.com/user-attachments/assets/7ffd07ca-0ee8-4c1d-98fd-023b19b7d756" />

there's a button on the screen, and it never hurts to randomly press buttons so i click it and the message changes

<img width="625" height="196" alt="image" src="https://github.com/user-attachments/assets/3df591d3-6ac8-4d66-8745-5bab9080cb66" />

now the site's url appears instead of the blank space, and the url on the search bar changed to an index.php page.
Also when inspecting i saw that the button for the refresh page is a link to the index.php page

<img width="586" height="365" alt="image" src="https://github.com/user-attachments/assets/52c3c5d2-9640-4725-9b88-3af3b7b2252f" />

this made me think it had something to do with the network http requests so i opened the network section of the dev tools and looked at the index.php request packet fields and matched them to the changing message
(taken when the message showed that i came from http://natas4.natas.labs.overthewire.org/index.php)

<img width="783" height="671" alt="image" src="https://github.com/user-attachments/assets/1b946601-96cf-4e28-bd75-ce4bec261182" />

the main suspects were the requestURL and the Referer fields, and I was pretty confident the requestURL field is ok, so I wanted to try changing the Referer.

At first I did it with curl because it was easier by right clicking the request packet and choosing copy -> copy as cURL, and then changing the referer field to the natas5 address as the clue message suggests.

But I wanted to see the result with my own eyes, so I decided it was high time to learn how to use the ZAP Proxy tool that was suggested on the beginning of the challenge.

there's a pop up window so we're gonna say no thanks and press start

<img width="453" height="225" alt="image" src="https://github.com/user-attachments/assets/f587a953-2933-487b-a619-d564b9a02f04" />

Now we have this big ass window and don't know what to do

<img class="breakout-img" alt="image" src="https://github.com/user-attachments/assets/301ec391-c855-4b16-8030-4e346f054990" />

After some messing around and googling I figured out the steps.

we have this bar/tab full of useful buttons near the top, we're gonna use it.
<img width="347" height="34" alt="image" src="https://github.com/user-attachments/assets/87d574fb-0722-4eda-807d-ddd1def3ab64" />

I wanna open the proxy browser to intercept the packets, so I'm gonna pick this browser icon at the top bar
<img width="65" height="40" alt="image" src="https://github.com/user-attachments/assets/444d63a1-aae4-4bf4-86bf-2da8f342d0a3" />

It's gonna open microsoft edge or another browser I can pick by pressing the small arrow next to it.
in the new browser window I'll enter the natas4 website and enter the login details, which will give us the same page from the beginning.

<img class="breakout-img" alt="image" src="https://github.com/user-attachments/assets/19abf19b-a8b2-4e1d-ba80-07c04e086d99" />

Now what we're gonna do is go back to the proxy app and click the green dot on the left of the top bar that will intercept network traffic and allow us to change it as we please

<img width="354" height="47" alt="image" src="https://github.com/user-attachments/assets/c25d94fa-25cc-40d0-a747-a9940776a01b" />

Now we're gonna press the refresh button and capture the intercepted request

<img width="1272" height="599" alt="image" src="https://github.com/user-attachments/assets/6905b374-9e5a-4b37-ba4f-7b3a75617821" />

we can see our target Referer field, and we're gonna change it to the url in the clue:

<img width="1266" height="521" alt="image" src="https://github.com/user-attachments/assets/a766000b-63d1-4d40-af12-4ffdd1a772c1" />

and press the small gray-blue arrow next to the intercept button to send the packet
<img width="25" height="27" alt="image" src="https://github.com/user-attachments/assets/9491aa3a-cb17-47a6-a961-a3ff98918c9a" />

now we'll be able to see the response from the site:

<img width="1263" height="606" alt="image" src="https://github.com/user-attachments/assets/09ae6c5a-f995-4248-a78a-389578aec90a" />

we're gonna pass it along so our browser will receive it using the same arrow, and if we look at the proxy browser now:

<img width="631" height="176" alt="image" src="https://github.com/user-attachments/assets/56f577ce-f1d4-4ea3-be8e-4f6858576f59" />

the password is:
e4z2Noy3oqwPJUWzJH0dseN67Cn1sy2M

### Natas 5

*Posted: 2026-12-23*

now we get a message

<img width="623" height="141" alt="image" src="https://github.com/user-attachments/assets/ab6f7cd3-3b65-47d5-a6ac-95fa59633b7e" />

when inspecting network traffic we can see that a cookie called "loggedIn" is passed as a header, very insecure!

<img width="631" height="691" alt="image" src="https://github.com/user-attachments/assets/d275c7ac-5974-4c5d-a128-047d993acccb" />

<img width="286" height="26" alt="image" src="https://github.com/user-attachments/assets/cb45b419-2184-4d10-b438-cd8aadcd4364" />

we'll take advantage of that to change the cookie and gain access using the proxy like before, or alternatively, just alter the cookie value through the web developer tools in the application tab:

<img width="849" height="366" alt="image" src="https://github.com/user-attachments/assets/54dddd60-67cc-464a-b785-924fe503a938" />

double click on the value and press 1 to change its value:

<img width="298" height="62" alt="image" src="https://github.com/user-attachments/assets/3a1e35ec-0151-4091-871a-4046356dee86" />

now reload the page:

<img width="618" height="155" alt="image" src="https://github.com/user-attachments/assets/3718b971-d18a-4ace-a4e2-e198646ed40c" />

good job, the password is:
7mhjtShJAcld2NYbKHEadnhEwRn2P8VT

### Natas 6

*Posted: 2026-12-26*

we can see a textbox that tells us to input a secret to submit, and a button that links to the source code:

<img width="622" height="200" alt="image" src="https://github.com/user-attachments/assets/a6bcf53b-a4b2-400f-8b49-5bcabd8171b2" />

we can see its a simple PHP code that checks the value we input as a part of a sent post request against its secret variable:

<img width="556" height="194" alt="image" src="https://github.com/user-attachments/assets/66826a6f-6fa4-4aef-93f9-ecfadc67ac1c" />

an interesting thing is that the secret is added to the code from another file, which is added by using include and the file's path. So what will happen if we navigate to that file?

I'll try navigating to the secret's page by adding to the site's url:

<img width="610" height="184" alt="image" src="https://github.com/user-attachments/assets/becb217e-3d5d-4a56-96eb-2bcdfbcb08e9" />

and we found the secret's value! we're gonna put it in the box in the main page and....

<img width="617" height="229" alt="image" src="https://github.com/user-attachments/assets/5c849c0a-f8e7-4a1c-affc-02e751688b0b" />

nicely done. The password is:
B1szg95UcTnrzwnF3i3TzYHlyYh8iBV0

### Natas 7

*Posted: 2026-12-26*

This time we only get 2 links to the Home and About pages.

<img width="629" height="164" alt="image" src="https://github.com/user-attachments/assets/5cf83c58-ef8e-4b58-b8e4-60d3c5afdc28" />

when we press them we can see that a text that says "this is the front/about page appears, but if we open the inspect window we can see 2 interesting things:

<img width="531" height="166" alt="image" src="https://github.com/user-attachments/assets/e4c38033-12bc-4c96-b9fc-e8d10c469649" />

first, we get the file path for the natas8 password, and we can see in the url and in the inspect that when we press the links the website passes a variable to the server that tells it where we need to navigate, home or about page.

If we abuse that page variable we could try accessing the file with the password for Natas8:
http://natas7.natas.labs.overthewire.org/index.php?page=/etc/natas_webpass/natas8

And voila!

<img width="619" height="169" alt="image" src="https://github.com/user-attachments/assets/80d2eb2a-cb01-4273-ac5d-d23eaf791b28" />

The password is:
ugXL95KQmUAJJj6bMezOlBNDyI9Imwkc

### Natas 8 

*Posted: 2026-12-26*

Now we get the same "input secret" screen with the source code:

<img width="614" height="190" alt="image" src="https://github.com/user-attachments/assets/8d714764-f95b-4e5a-a9d5-23d64514cc0e" />

but at least the source code is different!

<img width="518" height="252" alt="image" src="https://github.com/user-attachments/assets/8ffa9f23-ede2-488a-a2c3-f15892757b2f" />

this one seems pretty easy, we get the encoded secret and we can see the actions that encoded it- encoding to base64, then reversing the string, and finally converting binary to hex.

I used an online php sandbox at http://onlinephp.io to write the reverse code:

<img width="601" height="645" alt="image" src="https://github.com/user-attachments/assets/be118453-a38a-47fc-a9e9-2f6c68a842db" />

and after trying the resulting secret "oubWYf2kBq":

<img width="627" height="232" alt="image" src="https://github.com/user-attachments/assets/6a1801f5-04d1-4a04-8fd4-b9be9687236c" />

The password is:
UdxmI27dTaXmnd1rxKQTfws6jihTdcQ9

### Natas 9

*Posted: 2026-12-26*

this time we got an interesting page, it looks like a page for finding words containing the user's input:

<img width="624" height="230" alt="image" src="https://github.com/user-attachments/assets/2b75deae-991c-42c1-b0e8-7bc2508ec453" />

and if we look at the source code:

<img width="577" height="222" alt="image" src="https://github.com/user-attachments/assets/2538364b-5201-4b4d-b213-0737c5c63eb8" />

we can see that as long as our input isn't empty, its passed to the server, which then uses a grep command to look up our input in a file called dictionary.txt, we can use that!

we know that the password for natas x is stored in /etc/natas_webpass/natasx so we can try injecting the grep command with something of our own:
inputting the string "\\w /etc/natas_webpass/natas10 #" makes it so that the grep command looks up any letter(the "\\w" flag), inside the file that contains the password for natas10(/etc/natas_webpass/natas10).
Finally we use a hashtag to comment the following dictionary.txt part.

the new url with our input will look like this(except some character escapes that won't affect the operation):
natas9.natas.labs.overthewire.org/?needle=-\\w /etc/natas_webpass/natas10 #

and the result:

<img width="619" height="250" alt="image" src="https://github.com/user-attachments/assets/af228234-84cb-49d0-b80c-3cdff833f928" />

ggez. The password is:
EgjlkzB6E8LJyf2Obt4q7q4ewt5ZWSNv

### Natas 10

*Posted: 2026-12-26*

they've limited the input now for security!

<img width="618" height="262" alt="image" src="https://github.com/user-attachments/assets/e0a79025-7b8a-435f-910a-d7e67f7e748a" />

let's see the new source code:

<img width="410" height="282" alt="image" src="https://github.com/user-attachments/assets/60f80446-d6ff-4da2-bb58-e62208d373c0" />

okay.... honestly i dont think it affects us lol. Let's try the same input(important to change the path from natas10 to natas11):

<img width="620" height="356" alt="image" src="https://github.com/user-attachments/assets/68b160d6-11d8-4d2a-9ae2-65590d2fc90c" />

looks like the script ran into some error, but that doesn't affect us. we still got the job done.
The password is:
VUMQDmuITOEHzhviLE5V0VG9cPMQkyxd

### Natas 11
