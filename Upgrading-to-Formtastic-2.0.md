## TODO

If you discover anything you needed to do when upgrading, make a note here

[[http://richardhulse.blogspot.com/2011/06/upgrading-to-formtastic-20.html]] is a good post on upgrading to 2.0 and converting old-style custom inputs to the new style.

Change `buttons` to `actions` and `commit_button` to `action`. For example, consider the following code from Formtastic 1.2:

    <%= f.buttons do %>
      <%= f.commit_button, 'Save Changes' %>
    <% end %>

Now changes to:

    <%= f.actions do %>
      <%= f.action :submit, :label => 'Save Changes' %>
    <% end %>