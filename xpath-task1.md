<!-- Write the XPath to locate the main h1 element. -->
abs: /html/body/header/h1
rel:*//h1[@id= "mainTitle"]

<!--Write the XPath to select the About Us navigational link. -->

abs: /html/body/header/nav/li[2]
rel: *//a[normalize-space(.) = "About Us"]
rel : //nav//*[text() = "About Us"]

<!--Write the XPath to select the Graphic Design dropdown link. -->
abs : /html/body/header/nav/ul/li[3]/ul/li[2]/a
rel : *//a[@text()="Graphic Design"]
rel : *//ul[@class = "dropdown"]//a[normalize-space(.) = "Graphic Design"]

<!--Write the XPath to select the team member’s name Jane Smith -->
abs : /html/body/main/section[@id = "about"]/div/div/ul/li[2]/h4
rel : //h4[normalize-space(.) = "Jane Smith"]

<!--Write the XPath to select the description (which is inside the paragraph) of SEO Services -->
abs : /html/body/main/section[@id="services"]/div[@class = "service-list"]/div[3]/p
rel : //ul[@class = "service-item" ]//h3[normalize-space(.)= "SEO Services" ]

<!--Write an XPath expression to select all service items in the "Our Services" section. -->
abs : /html/body/main/section[@id="services"]/div[@class = "service-list"]/div[@class="service-item"]
rel : //section[@id="services"]/div[@class = "service-item" ]

<!--What is the XPath to select the email input field in the contact form? -->
abs : /html/body/main/section[@id="contact"]/form[@id="contactForm"]/label[normalize-space(.) = "Email:"], following-sibling::input[@type="email"]
rel : //form[@id="contactForm"]/label[normalize-space(.) = "Email:"], following-sibling :: input[@type="email"]

<!--How would you write an XPath to select the entire contact form?-->
abs : /html/body/main/section[@id = "contact"]/form[@id="contactForm"]
rel : //form[@id="contactForm"]

<!--Provide the XPath to select the footer paragraph element. -->
abs : /html/body/footer/p
rel : //footer/p
<!--What is the XPath to select the first team member's (<h4>) name? -->
abs : /html/body/main/section[@id = "about"]/div[@class="content"]/div[@class="team"]/ul/li[1]/h4[1]
rel : //div[@class="team"]//h4[1]
<!--How can you select the description of the second service item using XPath? -->
abs : /html/body/main/section[@id="services"]/div[@class="service-list"]/div[@class="service-item"][2]/p
rel : //div[@class="service-list"]/div[@class="service-item"][2]/p

<!--What is the XPath to select the "Contact Us" section header (<h2> element)? -->
abs : /html/body/main/section[@id="contact"]/h2[@class="sectionTitle"]
rel : //section[@id="contact"]/h2[@class="sectionTitle"]
<!--Write an XPath expression to select all links within the dropdown under the "Services" navigation item. -->
abs : /html/body/header/nav/ul/li[3]/ul[@class = "dropdown"]/li/a
rel : //ul[@class = "dropdown"]/li/a
<!--What is the XPath to select the first<li> under the "Our Team" section? -->
abs : /html/body/main/section[@id="about"]/div[@class="content"]/div[@class="team"]/ul/li[1]
rel : //div[@class="team"]/ul/li[1]
<!--Provide the XPath to locate the "Send Message" button in the contact form. -->
abs : /html/body/main/section[@id = "contact"]/form[@id="contactForm"]/textarea[@id = "message"]/following-sibling :: input[@value="Send Message"]
rel : //textarea[@id = "message"]/following-sibling :: input[@value="Send Message"]


