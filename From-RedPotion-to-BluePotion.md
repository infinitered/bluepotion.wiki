This page will serve to help RedPotion developers write their app in BluePotion.

**Things that are the same**

RMQ - we still have the ability to use RubyMotionQuery

ProMotion - we have the android version of ProMotion

Newclear - We can still use rake newclear to clean build but "rake nuke" command isn't there

**Library Package Manager**

Motion-CocoaPods -> Motion-Gradle

**BubbleWrap Persistence (NSUserDefaults) Replacement**

PackingPeanut gem will let you use ```App::Persistence``` again

**Asynchronous Tasks**

Check out motion-async gem. Comes with BluePotion.

```ruby
async do
  load_a_lot_of_data()
end.on(:completion) do |data|
  update_ui(data)
end
```

**Compile lib directory**

Rubymotion doesn't do this by default

Add
```ruby
app.files += Dir.glob("lib/**")
```

To Rakefile in the config section

**UI Components**

```ruby
  Label = Android::Widget::TextView
  TextView = Android::Widget::TextView
  EditText = Android::Widget::EditText
  ImageView = Android::Widget::ImageView
  Button = Android::Widget::Button
  CalendarView = Android::Widget::CalendarView
  Toast = Android::Widget::Toast
  ListView = Android::Widget::ListView
```

Use Potion::<thing> where <thing> is one of the things before = up there to get your components for #append.

**AFMotion -> Volley_Wrap**

Volleywrap is a wrapper around Google's Volley HTTP library.

```ruby

    def context
        getApplicationContext
    end

    def client
        @client ||= VW::SessionClient.new(context, endpoint)
        @client
    end

    def endpoint
      "https://example.com/api/v1"
    end

   def api_method
      client.post("/endpoint.json") do |result|

      end
   end


```

**JSON**

You may be used to AFMotion's automatic handling of JSON. We don't have it on Android (yet).

Use Moran (by Darin Wilson). It comes with BluePotion.

```ruby

    client.post("/endpoint.json") do |result|

       hash = Moran.parse(result.body)

    end

    # if you need to generate JSON use Moran.generate

```

**RedAlert**

RedAlert is an iOS RubyMotion Gem by Gant Laborde (@GantMan). A similar interface is supported in BluePotion.

```ruby
  rmq.app.alert(title: "Title", message: "Message")
  
  # one butan
  # also callback structure
  rmq.app.alert(title: "Error",
    message: "Not enough jet fuel to make re-entry",
    positive_button: "Eject, eject!",
    negative_button: nil) do |input_text|
     # ...

    end

   # (simple, one text field!) input
    rmq.app.alert(title: "What's your name?",
      style: :input,
      message: "Input name to prevent program from crashing frequently",
      positive_button: "Yes, it is I!",
      negative_button: nil) do |button_text, input_text|
      # ...
  
    end

```

**Internal Database**

You will use the internal SQLite database (I hope.) Currently this isn't working well for me. I'm looking into it. The hope is to have something like CoreDataQuery but for Android. If I can get past the current issue there's nothing stopping it. There is are no Android RubyMotion SQLite gems right now unfortunately.