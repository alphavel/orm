# Alphavel ORM Package

Eloquent-like relationships for Alphavel Model.

## Installation

```bash
composer require alphavel/orm
```

## Usage

### Define Relationships

```php
use Alphavel\Database\Model;
use Alphavel\ORM\HasRelationships;

class User extends Model
{
    use HasRelationships;
    
    protected string $table = 'users';
    
    public function posts()
    {
        return $this->hasMany(Post::class);
    }
    
    public function profile()
    {
        return $this->hasOne(Profile::class);
    }
    
    public function roles()
    {
        return $this->belongsToMany(Role::class, 'user_roles');
    }
}

class Post extends Model
{
    use HasRelationships;
    
    protected string $table = 'posts';
    
    public function user()
    {
        return $this->belongsTo(User::class);
    }
    
    public function comments()
    {
        return $this->hasMany(Comment::class);
    }
}
```

### Query Relationships

```php
// Lazy loading
$user = User::find(1);
$posts = $user->posts;

// Eager loading (prevents N+1)
$users = User::with('posts', 'profile')->get();

// Nested eager loading
$users = User::with('posts.comments')->get();

// Relationship queries
$user->posts()->where('published', true)->get();
$user->posts()->orderBy('created_at', 'desc')->limit(10)->get();
```

## Relationships

- `hasOne()` - One-to-one
- `hasMany()` - One-to-many
- `belongsTo()` - Inverse of one-to-many
- `belongsToMany()` - Many-to-many
- `hasManyThrough()` - Has many through
- `morphOne()` - Polymorphic one-to-one
- `morphMany()` - Polymorphic one-to-many

## Performance
- **N+1 prevention** with eager loading
- **Query result caching**
- **Lazy loading** by default
- **< 2% overhead** with proper eager loading

## License
MIT
