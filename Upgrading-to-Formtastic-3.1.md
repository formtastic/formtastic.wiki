# Upgrading to Namespaced Input Finders

## TL;DR

Open your `config/initializers/formtastic.rb` and add there two lines:

```ruby
Formtastic::FormBuilder.action_class_finder = Formtastic::ActionClassFinder
Formtastic::FormBuilder.input_class_finder = Formtastic::InputClassFinder
```

This will be default in 4.0. Now, unless you changed any of `input_class(as)`, `custom_input_class_name(as)`, `standard_input_class_name(as)` and their relevant counterparts for `action` everything should work as before.

## Changing how Formtastic looks up inputs/actions

Formtastic used to constantize class of inputs in `Formtastic::FormBuilder#input_class(as)` while getting the right name from `custom_input_class_name(as)` or `standard_input_class_name(as)`. It worked the same way for actions, but just calling different methods.

Now however, Formtastic::FormBuilder has two settings: `input_class_finder` and `input_namespaces`.
How the input/action lookup works now is following: instantiate class finder with input namespaces, and ask it for the constant. [Class finder](http://www.rubydoc.info/gems/formtastic/Formtastic/NamespacedClassFinder) then generates the correct name for input/action and tries to find that constant in defined namespaces.

The `Formtastic::FormBuilder.(input|action)_namespaces` setting is just an array. By default for inputs it is `[::Object, ::Formtastic::Inputs]` and for actions `[::Object, ::Formtastic::Actions]`. If you need to add another scope, just add it to the array to correct position.

If you want to change the name of the class, you need to create [own class finder](http://www.rubydoc.info/gems/formtastic/Formtastic/NamespacedClassFinder) and set it to `Formtastic::FormBuilder.(input|action)_class_finder`.