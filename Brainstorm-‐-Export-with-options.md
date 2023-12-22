# Définition de l'Interface et des Options

```go
type StorageOption func(Storage) error

type Storage interface {
    Read(options ...StorageOption) (interface{}, error)
    Write(data []YourStruct, options ...StorageOption) error
}
```

# Implémentation pour Redis

```go
type RedisStorage struct {
    client *redis.Client
    key    string
    db     int
}

func NewRedisStorage(addr string, password string) *RedisStorage {
    return &RedisStorage{
        client: redis.NewClient(&redis.Options{
            Addr:     addr,
            Password: password,
        }),
    }
}

func (rs *RedisStorage) applyOptions(options ...StorageOption) error {
    for _, option := range options {
        if err := option(rs); err != nil {
            return err
        }
    }
    return nil
}

type RedisStorage struct {
    client *redis.Client
    key    string
    db     int
    format StorageFormat
}

func (rs *RedisStorage) Write(data interface{}, options ...StorageOption) error {
    if err := rs.applyOptions(options...); err != nil {
        return err
    }

    var serializedData []byte
    var err error

    switch rs.format {
    case FormatJSON:
        serializedData, err = json.Marshal(data)
    case FormatCSV:
        // Implémentez la sérialisation CSV
    default:
        return fmt.Errorf("format non pris en charge")
    }

    if err != nil {
        return err
    }

    ctx := context.Background()
    return rs.client.Set(ctx, rs.key, serializedData, 0).Err()
}
```

# Implémentation pour le Système de Fichiers

```go
type FileSystemStorage struct {
    path string
}

func NewFileSystemStorage() *FileSystemStorage {
    return &FileSystemStorage{}
}

func (fss *FileSystemStorage) applyOptions(options ...StorageOption) error {
    for _, option := range options {
        if err := option(fss); err != nil {
            return err
        }
    }
    return nil
}

func (fss *FileSystemStorage) Read(options ...StorageOption) ([]YourStruct, error) {
    if err := fss.applyOptions(options...); err != nil {
        return nil, err
    }

    // Lire le fichier à partir de fss.path
}

func (fss *FileSystemStorage) Write(data []YourStruct, options ...StorageOption) error {
    if err := fss.applyOptions(options...); err != nil {
        return err
    }

    // Écrire les données dans le fichier à fss.path
}
```

# Options de Stockage

```go
func WithPath(path string) StorageOption {
    return func(s Storage) error {
        if fs, ok := s.(*FileSystemStorage); ok {
            fs.path = path
            return nil
        }
        return fmt.Errorf("option WithPath non applicable")
    }
}

func WithRedisKey(key string) StorageOption {
    return func(s Storage) error {
        if rs, ok := s.(*RedisStorage); ok {
            rs.key = key
            return nil
        }
        return fmt.Errorf("option WithRedisKey non applicable")
    }
}

func WithRedisDB(db int) StorageOption {
    return func(s Storage) error {
        if rs, ok := s.(*RedisStorage); ok {
            rs.db = db
            return nil
        }
        return fmt.Errorf("option WithRedisDB non applicable")
    }
}

type StorageFormat int

const (
    FormatJSON StorageFormat = iota
    FormatCSV
)

type StorageOption func(Storage) error

func WithFormat(format StorageFormat) StorageOption {
    return func(s Storage) error {
        if st, ok := s.(*YourStorageType); ok {
            st.format = format
            return nil
        }
        return fmt.Errorf("option WithFormat non applicable")
    }
}

```

# Utilisation

```go
func main() {
    redisStorage := NewRedisStorage("localhost:6379", "")
    fsStorage := NewFileSystemStorage()

    // Utiliser RedisStorage avec des options
    redisData, err := redisStorage.Read(WithRedisKey("your_key"), WithRedisDB(0), WithFormat(FormatJSON))
    if err != nil {
        log.Fatal(err)
    }

    // Utiliser FileSystemStorage avec une option
    fsData, err := fsStorage.Read(WithPath("/path/to/your/file"), WithFormat(FormatCSV))
    if err != nil {
        log.Fatal(err)
    }
}
```
