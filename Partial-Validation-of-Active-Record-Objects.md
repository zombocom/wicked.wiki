
This question comes up a lot, people want to have an object, lets call it a `Product` that they want to create in several different steps. Let's say out product has a few fields `name`, `price`, and `category` and to have a valid product all these fields must be present. 


## The Problem

Saving a partial object with validations.

```ruby
class Product < ActiveRecord::Base
  validates :name, :price, :category, :presence => true

end
````

Now If we have a super simple wizard controller, we wouldn't be able to save our `Product` because our validations would fail.

```ruby
class ProductController < ApplicationController
  include Wicked::Wizard

  steps :add_name, :add_price, :add_category

  def show
    @product = Product.find(params[:product_id])
    render_wizard
  end


  def update
    @product = Product.find(params[:product_id])
    @product.update_attributes(params[:product])
    render_wizard @product
  end


  def create
    @product = Product.create
    redirect_to wizard_path(steps.first, :product_id => @product.id)
  end
end
```

OhNo!

## The Solution

The best way to work around this problem is to save the state of our product in the database and use conditional validation. To do this we're going to add a `status` field to our `Product` class.

```ruby
class ProductStatus < ActiveRecord::Migration
  def up
    add_column :products, :status, :string
  end

  def down
    remove_column :product, :status
  end
end
````

Now we want to add some states to our `Product` model. 

```ruby
  def active?
    status == 'active'
  end
````

And we can add a conditional validation to our model.

```ruby
class Product < ActiveRecord::Base
  validates :name, :price, :category, :presence => true, :if => :active?

  def active?
    status == 'active'
  end
end
```

Now we can create our `Product` and we won't have any validation errors, though you'll want to remember to change the status of our Product on the last step.


```ruby
class ProductController < ApplicationController
  include Wicked::Wizard

  steps :add_name, :add_price, :add_category

  def update
    @product = Product.find(params[:product_id])
    params[:product][:status] = 'active' if step == steps.last
    @product.update_attributes(params[:product])
    render_wizard @product
  end
  
```

## Great, but...

So that works well, but what if we want to disallow a user to go to the next step unless they've properly set the value before it. We'll need to split up or validations to support multiple conditional validations. 


# TODO



