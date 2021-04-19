BaseModel Class, compatible with Laminas\Hydrator\ArraySerializableHydrator

```php
class BaseModel {
    public function __get(string $name) {
        $method = $this->getPropertyClassMethod("get", $name);
        if (is_null($method)) {
            return $this->{$name};
        }
        return $this->{$method}();
    }

    public function populate(array $data) {
        foreach ($data as $k => $v) {
            $method = $this->getPropertyClassMethod("set", $k);
            if (is_null($method)) {
                $this->{$k} = $v;
            } else {
                $this->{$method}($v);
            }
        }
    }


    public function getArrayCopy() : array {
        $result = [];
        $reflection = new ReflectionClass($this);
        foreach ($reflection->getProperties() as $property) {
            if ($this->{$property->name} instanceof BaseModel) {
                $result[$property->name] = $this->{$property->name}->getArrayCopy();
            } else {
                $method = $this->getPropertyClassMethod("get", $property->name);
                if (is_null($method)) {
                    $result[$property->name] = $this->{$property->name};
                } else {
                    $result[$property->name] = $this->{$method}();
                }
            }
        }
        return $result;
    }

    private function getPropertyClassMethod($type = "get", $property, $throw_error = true) : ?string {
        $method = sprintf("%s%s", $type, implode('', array_map('ucfirst', explode('_', $property))));
        if (method_exists($this, $method)) {
            return $method;
        }
        return null;
    }
}
```

CollectionModel, extension of ArrayObject. User can lock which object can be input in collection
```php
use Laminas\Stdlib\ArraySerializableInterface;
use ArrayObject;
use Exception;

class CollectionModel extends ArrayObject implements ArraySerializableInterface {
    protected $object = null;

    public function setObject(string $object) {
        if (!class_exists($object)) {
            throw Exception("Class not exist");
        }
        $this->object = $object;
    }

    public function append($item) : void {
        if (is_array($item)) {
            array_map([$this, "appendFilter"], $item);
        } else {
            $this->appendFilter($item);
        }
    }

    public function getArrayCopy() : array {
        $result = [];
        foreach ($this as $data) {
            if ($data instanceof ArraySerializableInterface) {
                $result[] = $data->getArrayCopy();
            } else {
                $result[] = $data;
            }
        }
        return $result;
    }

    private function appendFilter($item) : void {
        if ($this->isValid($item)) {
            parent::append($item);
        }
    }

    private function isValid($item) : bool {
        if (is_null($this->object)) {
            return true;
        }
        return is_a($item, $this->object);
    }
}
```