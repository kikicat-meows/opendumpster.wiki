# `users`

| col | data type | details |
|----------|----------|--------------------|
| `id` | integer | not null, primary key|
| `username` | string | not null, indexed, unique |
| `email` | string | not null, indexed, unique |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `phone` | integer | not null |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique|
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `add_index :users, :username, unique: true`
* `add_index :users, :email, unique: true`
* `add_index :users, :session_token, unique: true`
* `has_many :owned_restaurants`
* `has_many :reservations`
* `has_many :favorites`
* `has_many :favorite_restaurants, through: :favorites, source: :restaurant`
* `has_many :reviews`

# `restaurants`

| col | data type | details |
|----------|----------|--------------------|
| `id` | integer | not null, primary key|
| `name` | string | not null, indexed |
| `address` | string | not null |
| `city_id` | integer | not null, foreign key, indexed |
| `phone` | integer | not null |
| `website` | string | not null |
| `description` | text | optional |
| `owner_id` | integer | not null, foreign key, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `add_index :restaurants, :name`
* `add_index :restaurants, :city_id`
* `add_index :restaurants, :owner_id`
* `belongs_to :city`
* `belongs_to :owner (referencing user table primary key)`
* `has_many :reservations`
* `has_many :favorites`
* `has_many :favorite_diners, through: :favorites, source: :user`
* `has_many :reviews`
* `has_many :cuisines`
* `has_many :operation_hours`
* `has_many :reservation_capacities`

# `cuisines`

| col | data type | details |
|----------|----------|--------------------|
| `id` | integer | not null, primary key|
| `type` | string | not null, indexed |
| `restaurant_id` | integer | not null, foreign key, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `add_index :cuisines, :type`
* `belongs_to :restaurant`

# `cities`

| col | data type | details |
|----------|----------|--------------------|
| `id` | integer | not null, primary key|
| `name` | string | not null, indexed |
| `country` | string | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `add_index, :cities, :name`
* `has_many :restaurants`

# `reservations`

| col | data type | details |
|----------|----------|--------------------|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key, indexed |
| `restaurant_id` | integer | not null, foreign key, indexed |
| `timeslot_id` | integer | not null, foreign key, indexed |
| `date` | datetime | not null, indexed |
| `seats` | integer | not null |
| `cancellation` | boolean | not null, default to false |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `add_index :reservations, :user_id`
* `add_index :reservations, :restaurant_id`
* `add_index :reservations, :timeslot_id`
* `add_index :reservations, :date`
* `belongs_to :timeslot`
* `belongs_to :user`
* `belongs_to :restaurant`

# `timeslots`

| col | data type | details |
|----------|----------|--------------------|
| `id` | integer | not null, primary key |
| `day` | string | not null, indexed | 
| `start_time` | datetime | not null |
| `end_time` | datetime | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `add_index :timeslots, :day`
* `has_many :reservations`
* `has_many :operation_hours`
* `has_many :reservation_capacities`

# `operation_hours`

| col | data type | details |
|----------|----------|--------------------|
| `id` | integer | not null, primary key |
| `restaurant_id` | integer | not null, foreign key, indexed |
| `timeslot_id` | integer | not null, foreign key, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `add_index :operation_hours, :restaurant_id`
* `add_index :operation_hours, :timeslot_id`
* `belongs_to :restaurant`
* `belongs_to :timeslot`

# `reservation_capacities`

| col | data type | details |
|----------|----------|--------------------|
| `id` | integer | not null, primary key |
| `restaurant_id` | integer | not null, foreign key, indexed |
| `timeslot_id` | integer | not null, foreign key, indexed |
| `capacity` | integer | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `add_index :reservation_capacities, :restaurant_id`
* `add_index :reservation_capacities, :timeslot_id`
* `belongs_to :restaurant`
* `belongs_to :timeslot`

# `favorites`

| col | data type | details |
|----------|----------|--------------------|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key, indexed |
| `restaurant_id` | integer | not null, foreign key, indexed |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

* `add_index :favorites, [:user_id, :restaurant_id], unique: true`
* `belongs_to :user`
* `belongs_to :restaurant`

# `reviews`

| col | data type | details |
|----------|----------|--------------------|
| `id` | integer | not null, primary key |
| `user_id` | integer | not null, foreign key, indexed |
| `restaurant_id` | integer | not null, foreign key, indexed |
| `overall_rating` | integer | not null |
| `food_rating` | integer | not null |
| `service_rating` | integer | not null |
| `ambiance_rating` | integer | not null |
| `comment` | text | optional |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |


* `add_index :reviews, :user_id`
* `add_index :reviews, :restaurant_id`
* `belongs_to :user`
* `belongs_to :restaurant`