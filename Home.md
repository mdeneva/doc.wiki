#Integrating Pusher with Drupal 8

##What are Push Notifications?

Simply put push notifications are the messages that pop on the screen of your mobile phone even when it is locked and the app that the message is sent by is not necessarily open (the only prerequisite is the user must have installed your app and opted in for receiving push notifications the first time they opened the app on their device).
App publishers use push notification messages to engage users and present them with relevant messages and content. 
As push notification technology becomes more and more sophisticated, mobile push messages become an integral part of any successful marketing strategy. 

##Why Should You be Using Pusher 

Using Pusher you can instantly update browsers, apps and IoT devices with new messages, content or events. Our event-based abstraction makes it simple to bind UI interactions to events that are triggered from any client or server. Once configured your push notification service will work on all platforms and devices your customers use. 

##Introduction to Drupal

Drupal is an open-source web content management platform for content, community, blogging,  e-commerce. Written in PHP it provides the back-end for at least 2.2% of all websites worldwide. 
Using Drupal reduces the development time for a new website (from weeks to days) and provides content management interface that is easy to use even by non-technical people, not to mention its rock-solid security, theming, clean-code and modern web-publishing capabilities.  

Since Drupal is an open-source platform there are thousands of contributors world-wide. Modularity is one of its core principles - new modules are constantly added and functionality builds up like lego bricks. In this tutorial we will be looking at integrating Pusher realtime message broadcasting into your Drupal websites or apps.

###Before We Begin
* You have installed Drupal 8.x by following the instructions here: [Installing Drupal](https://www.drupal.org/docs/8/install "Drupal Install")
  
* You are using PHP 5.5 or higher
* You have created an account at [Pusher](https://pusher.com "Pusher's Homepage")
. You will need your app_id, key and secret

* You have Composer Manager and Entity Drupal modules installed (Pusher Notification module requires those)

* You have enabled client events on your App settings tab after logging into [Pusher](https://pusher.com "Pusher's Homepage")



###Installing the Pusher Notification Module
1. Go to [Pusher Notification Module](https://www.drupal.org/project/push_notifications"Pusher Module Download Page"), download and install the module.
2. Run an update with Drush to pull in dependencies (aka “drush up”).
3. Configure the module (`<name_of_your_Drupal_website>/admin/config/pusher_integration`). Enter your Pusher *app_id*, *app key* and *secret* - those can be seen when you login into the  [Pusher](https://pusher.com "Pusher's Homepage") website and create an app. Choose the same cluster you are using for your app to be used by the Drupal module and save your configuration. 

  Note: Enabling debug logging on Drupal Watchdog is not recommended for production.

4. Save your configuration and check for any additional modules that need to be installed.


###Configuring the Channel-Path-Map

To use Pusher, you must create a mapping between the Pusher channels and your pages/paths.

For each specific page/path on your website, you need to configure a channel.

Open the <b>Channel-Path-Map</b> tab and enter a Pusher channel name and a *path pattern*. Since the path patterns support regex, you can quickly and easily create global channels that affect your whole site, or just certain sections of your Drupal website.


PUSHER CHANNEL NAME can contain the following values:

* presence-ANYSTRING: to create a presence channel
* private-ANYSTRING: to create a private channel
* ANYSTRING: Without <b>presence-</b> or <b>private-</b> in it, to create a public channel

>The Pusher Notification module will automatically set up the Pusher connection for you (based on your config settings). It can optionally create a presence channel automatically. All of those setting can be changed in the admin panel of your Drupal website.

###Setting up the Dependency
In your *.info.yml file, you need to set up the dependency so that Drupal knows that installing your module will require installing this one as well.

>>`name: MyModule`

>>`type: module` 

>>`description: Some description here.`

>>`package: MyModule`

>>`core: 8.x`

>>`dependencies:`

>>>` - pusher_integration:pusher_integration`


###Configuring the Server-Side PHP 

On the server side (in your app or module) you can simply broadcast commands as follows:

```PHP

       use Drupal\pusher_integration\Controller\PusherController;

  ...

       `$this->pusher = new PusherController( $configFactory, $currentUser );`

       `$data = array(`

                  `'someVar' => 'Some value',`

                  `'anotherVar' => 'Some other value'
                   );

        `$this->pusher->broadcastMessage( $this->configFactory, 'my-channel-name-here', 'my-event-name-here', $data );
```




Here is a more pseudo-complete example, with dependency injection:


```php
namespace Drupal\my_module\Controller;

use Drupal\Core\Controller\ControllerBase;
use Drupal\Core\Config\ConfigFactory;
use Drupal\Core\Session\AccountInterface;

use Drupal\pusher_integration\Controller\PusherController;

class MyController extends ControllerBase {

  protected $configFactory;
  protected $currentUser;
  protected $pusher;

  public function __construct( ConfigFactory $configFactory, AccountInterface $account )
  {
    $this->configFactory = $configFactory;
    $this->currentUser = $account;

    $this->pusher = new PusherController( $configFactory, $currentUser );
  }

  /**
   * {@inheritdoc}
   */
  public static function create(ContainerInterface $container) {
    return new static(
      $container->get('config.factory'),
      $container->get('current_user'),
    );
  }

  ...

  public function foo()
  {
		...

    $data = array(
      'someVar' => 'Some value',
      'anotherVar' => 'Some other value'
    );

    $this->pusher->broadcastMessage( $this->configFactory, 'my-channel-name-here', 'my-event-name-here', $data );

		...
  }

	...
}
```
### Configuring the Client-Side Javascript


The module will create a global Javascript object called pusher. You may use it to access the Pusher connection that is created automatically for you on page loads. Additionally, it will create the following global Javascript variables that can be used to access various Pusher channels:

pusher*
the global Pusher object
*pusherChannels*
array of public channels the user is subscribed to.
*privateChannels*
array of private channels the user is subscribed to.
*presenceChannels*
array of presence channels the user is subscribed to.

Here is an example of creating your own channel and subscribing to an event:

```javascript
var myChannel;

if (pusher)
{
  myChannel = pusher.subscribe(‘your-channel-name-here');

  // Bind to the “your-event-name-here" event, so we can listen for it to come across
  pusher.bind(‘your-event-name-here', function(data) {
	// Access your event information via the "data" object once the event is received by the client/browser
	console.log( data );
  });

}

```


If you have the need, you can also trigger/broadcast events straight from your app via Javascript as well:



```javascript
var triggered = someChannel.trigger('some-event-name', { your: data }

```