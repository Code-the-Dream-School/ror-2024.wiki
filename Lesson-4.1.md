## Debugging

### Getting Started with a Customer App

We will start the quick way. (You should have forked and cloned the repository, and run bundle install.) While in your Backend-validations directory, type:

`bin/rails generate scaffold Customer first_name:string last_name:string phone:string email:string
bin/rails db:migrate`

Then, edit your config/routes.rb. You are probably tired of seeing the plain Rails screen when you connect your browser to the root path of your application. Right after the Rails.application.routes.draw line of your routes.rb, put the line:

`root to: 'customers#index'`

This will configure the server to bring up this page when you connect to the root path.

### Try the Application Out

Start the rails server. Then, in the browser, go to your / URL path and try the application out. You will see that you can create customer records, edit them, show them, and delete them. Leave a few customer records in. So far, so good. However in our, now try this URL path
`/customers/567`
You will see the error screen that follows:

![https://github.com/Code-the-Dream-School/ror-2024/blob/main/images/activerecorderror.png?raw=true](https://github.com/Code-the-Dream-School/ror-2024/blob/main/images/activerecorderror.png)

So we debug, as described below.

### Now in Ruby: A Built-in Debugger

There is now a debugger built into current versions of Ruby. There is also a gemcalled debug to enable you to use the Ruby debugger in Rails. Previously, one would use a gem called Byebug, which worked much the same way. The debug gem is automatically added to the development and test section of the Gemfile when you generate a Rails instance.

### Using the Debugger

According to the error message, the problem occurs in line 67 of app/controllers/customers\_controller.rb. So, with our editor, we add a line that says just:

  `debugger`

right before the failing line in that file (right after def set\_customer). Then we re-run the server, and go to the /customers/567 url to duplicate the error. The browser will appear to hang waiting on the server.

Go to your command line session where you are running the server console. You will see something like this (an updated image would show “debugger” instead of “byebug”):

![](https://lh5.googleusercontent.com/ooOl1R4qpQGP1y-eY1_eOjFPL0aOtoiWiKvOgbrUxnPzzk0AWYTGZcgT1YXgX3ZO-waWK6SrNqJOKBA8KlzYUs0q3OCuMBuBRQm_J9PXgzas6KPRGe6o7g-sobSxaGZNukvNES8pwio)

### At the Debugger Prompt

You can now type into the server console session, and you can do anything you could do from the rails console, plus debugger commands. In particular, you can look at the value of variables. Type this:

  `params`

And it will show you the value of the parameters passed to the controller. In particular, it will show “id”=>”567”. Now type:

 `Customer.all`

and it will show you a list of the customer records you created. None of them have id 567, so that is the reason for the error. Type c and hit enter. This will allow the server to continue.

### Comments on the Debugger

This is a very short introduction to byebug. In practice, if you are developing a real application, you will have bugs. To fix them, you will use the debugger a lot! It’s a good idea to practice with it, by putting debugger statements at various points in the code and experimenting with what you can see. You can even put debugger statements in your erb files, by adding this line:

  `<% debugger %>`

It would be a good idea to learn more about debugging than is described in this short lesson. The commands available at the debugger prompt are described here. Also, a reference on using the debugger in Rails is here.  Have a look at these, although you do not need to go through them in detail at this time. You should now be familiar with the following command line tools: irb, which is the ruby interactive runtime; and bin/rails console, which is the rails console. Everything you can do from the rails console is can also be done in a debugger session.

Be sure to take all debugger statements out of the code before you push it to production! If the server does hit a debugger statement it will hang at that point."

## Some Rails Concepts

It can be useful to understand how Rails works under the covers. This part of the lesson explains a few things.

### The Flow for a Web Request

The Rails server is continually listening for web requests. When one arrives, the request may require that database access or other somewhat time consuming operations are done. But the server has to remain responsive to other requests. Ruby is multithreaded, so the request is handled on a worker thread, while the server continues to listen for more requests on the main thread. The server has a pool of threads, and one is dispatched with the information from the request.

With each request, the browser sends a verb (GET, PUT, PATCH, POST, or DELETE) to a URL, along with some other information such as headers, cookies, and, for PUT, PATCH, and POST, a request body. The URL and the verb determine the route of the request in Rails. The config/routes.rb file contains the information necessary to route the request, or to return a 404 if no route matches. Each route specifies a controller and a method to be invoked. In Rails, each controller is a class. The worker thread does a Controller.new to generate an instance of the matching controller class, and then it calls the corresponding method on the instance that is created. As you’ve seen, the controller performs various actions such as reads or writes to a database, and then returns one of two things: a page (using a render call) or a redirect. Only one of these can occur within a controller method, or it’s a code error. Once that is done, the controller method exits, so the worker thread goes back into the thread pool, waiting idle for the next task.

### Convention over Configuration

Rails is an “opinionated” framework. That means it sets a lot of stuff up automatically. Do `bin/rails` routes to see your routes. You will see that each has a URL, a verb, a controller, and a method. A route may also have an alias, a variable name by which it may be referenced in the code. The customers_path gives the name of a route, for example. But a lot of this is not specified in routes.rb. Rails assumes that for a URL starting with “customers”, there will be a CustomersController, and that if a POST comes in, that there will be a corresponding “create” method in that controller. The developer can override all of this by changing the routes.rb, and that’s often necessary, for example to add additional routes and controller methods.
Similarly, within the CustomersController, Rails assumes that one is accessing the Customer Active Record model. And Rails assumes that there are corresponding index, show, new, and edit views, with those names. If you look at CustomersController.rb, you’ll see that some of the methods are empty. That means all the defaults are being used. All of this naming derives from the URI.

### Saving State

The controller instance is not used after the worker thread completes. That object goes to garbage collection and all instance variables are discarded. Subsequent operations are handled by new instances of the controller class. So, suppose you need to save some state associated with the user. You have a number of choices. One bad idea is to put it in a class variable for the controller or some other kind of persistent server memory. That’s bad because all users accessing the application would have access to the same state data. Of course, you can store state data in a database. But, sometimes you want to store state data just for the user’s current logon session. You can do that as well, using the Rails session hash, which is associated with the session. The default session store in Rails is in a cookie, which is a key-value pair that is set by the server and sent from the client with every subsequent request. But there is a limit to the size of a cookie, about 4k or something, so one may need to use a database as well. Unfortunately we don’t use the session in this class, but you may want to check out the Rails documentation on this feature.

### PUT, PATCH, DELETE?

As we’ve built Rails applications so far, they are sending ordinary HTML, with little client side JavaScript. So, how can we do these other operations? Links in HTML only do GET, and forms in HTML only do POST. Rails provides a workaround to support the additional operations. It does a POST from the form and includes a hidden field in the form with the name “_method”. The value of this hidden field might be patch or put or delete. A normal POST is sent back to the server, with this information in the request body. The Rails router then routes the request as if it were a PATCH or PUT or DELETE. You can see this hidden field by going to the customer edit view in your browser and examining the form using developer tools. You’ll also see another hidden field with the name “authenticity_token”. The value is a long string of gobbledygook. This token is used to prevent a security attack called cross site request forgery. Our application doesn’t have any security, but it would need security if it were to be deployed to the internet.

Some students ask about PATCH vs. PUT. Best practice is to use PATCH to replace some of the attributes of an entry, and PUT to replace the whole thing. By default, Rails maps them both to the update method of the controller, but you can change this behavior, if your application were to need it, by changing routes.rb to send each of these operations to a different controller method.

### What about Internet Deployment?

We don’t get to that in this class, unfortunately, but you may elect to do this for your final project. You should not do this until you have protected write operations for your database with user logon, because otherwise users could make arbitrary changes to your database. Instructions can be found in General Information > Deploying Applications on the Internet. You’d have to add a logon to your application, and to protect access to controller methods. For Rails, you typically use the Devise gem to implement the logon."

## Exception Handling

Stop the server. Now we want to edit customers_controller.rb again. Add this line near the top of the file, right after the “class” line, but before the “before_action” line:

`rescue_from ActiveRecord::RecordNotFound, with: :catch_not_found`

And, add this method to the bottom of the file, right before the end that ends the class:

```
def catch_not_found(e)
      Rails.logger.debug(""We had a not found exception."")
      flash.alert = e.to_s
      redirect_to customers_path
end
```

### Explaining This Code

The rescue_from statement says that if an exception of the specified type occurs, call the catch_not_found method.
The Rails.logger.debug statement writes an entry to the Rails log. You will see it in the console, and it is also written to the log/development.log file.
The flash.alert statement takes the message from the exception and stores it in the flash object so that it can be displayed to the user.
The redirect_to statement puts up the index page again, so that the user does not see that other error page.

### Trying the Code Again

Now save the controller file, restart the server, and go to the /customers/567 URL again. You will see that the index page is shown, instead of the error. You will see that the “we had a not found exception” line is in the server log when you look at the console. BUT the user does not see the error message. We need to do more to make that work.

### Modifying the Layout

Edit the app/views/layouts/application.html.erb file. Add these lines, just below the <body> tag:

```
<% if flash[:alert].present? %>
    <p class=""my_alert""><%= flash[:alert] %></p>
<% end %>
```

### CSS Files for Rails are in the app/assets/stylesheets Folder

Open app/assets/stylesheets/application.css. Add this CSS style rule at the bottom:

```
.my_alert {
  color: red;
}
```

This corresponds to the my_alert class that was used in the application.html.erb file. We want alerts to show in red. (You can try adding other styling if you want this application to look cool, but let’s make this work first.)

### Now Try /customers/567 Again

You will see that you are once again directed to the index page, but at the top, in red, there will be an error message:
Couldn’t find Customer with ‘id’=567
This is a much more user friendly message than before."

## Validation

So far, we have talked about byebug, exception handling, logging, layouts, flash messages, and styles. Validation is next. Try this: Create several customers with blank first names or last names or phone numbers with letters in them or with email addresses that don’t have an @ sign. You will see that it just creates these nonsense entries. We wouldn’t want this in a production application. We want the entries to be validated so that they make sense.
We will use a gem called email-validator. Add this line to your Gemfile, above the development, test group:

`gem 'email_validator'`

Then run bundle install so that you pick up this gem.
Next, edit app/models/customer.rb. It should be changed to look like this:

```
class Customer < ApplicationRecord
 validates :first_name, presence: true, format: { with: /\A[a-z\-' ]+\z/i }
 validates :last_name, presence: true, format: { with: /\A[a-z\-' ]+\z/i }
 validates :phone, presence: true
 validates :phone, numericality: { only_integer: true }
 validates :phone, length: { is: 10 }
 validates :email, presence: true, email: true

 def full_name
   ""#{first_name} #{last_name}""
 end
end
```

### Explaining the Code

We have added validators, as described here: https://guides.rubyonrails.org/active_record_validations.html . The presence validator means that the entry can’t be blank. The numericality validator for the phone means that only digits are accepted. The length validator for the phone means that it must be 10 digits. (Note that this would not work for other countries, as they have numbers of different lengths.) For the email, we are using the email_validator gem. We are also using a regular expression to validate the format of the first and last name. We won’t explain regular expressions now, but they are good to learn. In this case, the expression provides a pattern that the first and last names must match.
Note: Validators do not correct entries that are already in the database. It only prevents new ones or updated ones from being incorrect.
The full_name method is not a validator. We’ll use that for something else.

### Trying the New Validators

Restart the server with the new code, and try to create a customer record with everything blank. You will see this message:
![](https://learn.codethedream.org/wp-content/uploads/2023/02/Screenshot-2023-02-27-at-10.19.18-AM.png)

### How These Messages Come Up

When the save is attempted for the new customer object, the validators run. If any of the validations fail, the record is not written to the database. Instead, error information, including messages, is stored in the customer object, so that they can be reported to the user. Suppose the object to be saved is @customer. Then @customer.errors.full_messages contains an array of messages about the failures.
Now look at app/views/customers/_form.html.erb . You will see a block at the start that starts if customer.errors.any? . This is the block that displays the error messages.
This error handling is provided because we generated the scaffold for customers. You will need to know how to code error handling within your controller, which is the subject of the next section."

## Error Handling

Edit app/controllers/customers_controller.rb. You will see a create and an update method. We won’t explain their current contents right now, because we are going to change them. Comment all the lines out between the def and the end for the create method. Do the same for the update method.
Now in the create method, put these lines:

```
@customer = Customer.new(customer_params)
@customer.save
flash.notice = ""The customer record was created successfully.""
redirect_to @customer
```

In the update method, put these lines:

```
@customer.update(customer_params)
flash.notice = ""The customer record was updated successfully.""
redirect_to @customer
```

These will make the functions work, but without error processing. Now, if you try to create a customer with blank fields, it will not give error messages. It won’t actually create the record, but it will tell you that it succeeded. (By the way, the flash.notice is displayed by the line at the top of app/views/customers/index.html.erb , where it puts out the notice.)

### Checking for Errors and Handling Them

We need to get our error messages back. Basically, if @customer.save succeeds, it will return the @customer object, updated with the newly created id. If it fails, typically because validation fails, it returns nil — and then we have to handle the error. The same is true of the update function. So change those methods as follows.

### The create Method With Error Handling

```
@customer = Customer.new(customer_params)
    if @customer.save
      flash.notice = ""The customer record was created successfully.""
      redirect_to @customer
    else
      render :new, status: :unprocessable_entity
    end
```

### The update Method With Error Handling

```
    if @customer.update(customer_params)
      flash.notice = ""The customer record was updated successfully.""
      redirect_to @customer
    else
      render :edit, status: :unprocessable_entity
    end
```

If @customer.save or @customer.update return non-nil values, that means they succeeded, and we can redirect back to the show page with a success message. If they return nil, we have the else processing. In that, we render the page again (put the previous screen back up), but pass the status of unprocessable_entry, and Rails, because that status is set, displays the error that occured.

### Additional Methods in the Customer Model Class

We added a full_name method to the Customer model class. Additional methods in model classes can be convenient. This will show how. Edit app/views/customers/_customer.html.erb . Replace this:

```
  <p>
    <strong>First name:</strong>
    <%= customer.first_name %>
  </p>

  <p>
    <strong>Last name:</strong>
    <%= customer.last_name %>
  </p>
```

with this:

```
  <p>
    <strong>Full name:</strong>
    <%= customer.full_name %>
  </p>
```

Here we add the full_name method we added to the Customer model class. Now go to the /customers url and you will see the difference.

(Time to save your work to github!)