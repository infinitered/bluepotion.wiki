This page will serve to help RedPotion developers write their app in BluePotion.


Compile lib directory

Rubymotion doesn't do this by default

Add
```ruby
app.files += Dir.glob("lib/**")
```

To Rakefile in the config section

UI Components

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

AFMotion -> Volley_Wrap

Volleywrap is a wrapper around Google's Volley HTTP library.