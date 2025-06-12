# Project Plan: SolarisHost

**Description:** A simple and user-friendly web hosting platform built on Ruby on Rails, providing domain management and basic hosting features.


## Development Goals

- [ ] Add `gem 'friendly_id'` to the Gemfile and bundle install.  Use `rails generate friendly_id` to add a slug to the domains table. Migrate the database.
- [ ] Configure tailwindcss-rails by running `rails tailwindcss:install` and set up a basic theme in `app/assets/stylesheets/application.tailwind.css`. Ensure the application layout uses Tailwind CSS classes.
- [ ] Modify the Domain model to include `belongs_to :user` association and add validations for `name`, `plan` and uniqueness of `name` scoped to the user. Include `extend FriendlyId` and set up friendly_id for the domain name.
- [ ] In the `DomainsController`, ensure that the `@domain = current_user.domains.build(domain_params)` in the `new` and `create` actions to associate domains with the currently logged-in user. Also, scope all `Domain` queries (e.g., `index`, `show`, `edit`, `update`, `destroy`) to the current user.  Use `before_action :authenticate_user!` to protect the controller actions.
- [ ] Customize the domain scaffold views (`index.html.erb`, `show.html.erb`, `_form.html.erb`) to use Tailwind CSS classes for a modern and responsive user interface.
- [ ] Implement a basic dashboard view (e.g., `/dashboard`) after login that displays the user's domains in a table format. The dashboard should link to domain details.
- [ ] Customize the Devise views (sign_in, sign_up) with Tailwind CSS for consistent styling.
- [ ] Add a `plan` selection dropdown to the domain form with options like 'Basic', 'Standard', and 'Premium'.
- [ ] Implement a status field for domains, allowing users to activate/deactivate them. Use a boolean field in the database and update the UI accordingly.
- [ ] Configure the root route to point to a welcome page with a login/register link for non-logged-in users and a dashboard for logged-in users.
- [ ] Implement simple domain name validation on the client-side using JavaScript or Stimulus to provide immediate feedback to the user.
- [ ] Add tests to the domain model, controller and user model
