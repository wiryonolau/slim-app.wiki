BaseModel Class, compatible with Laminas\Hydrator\ArraySerializableHydrator

```php
use Laminas\Hydrator\ArraySerializableHydrator;
use Laminas\Stdlib\ArraySerializableInterface;
use ReflectionClass;

class BaseModel implements ArraySerializableInterface {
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

    public function exchangeArray(array $data) {
        $this->populate($data);
    }

    public function getArrayCopy() : array {
        $result = [];
        $reflection = new ReflectionClass($this);
        foreach ($reflection->getProperties() as $property) {
            if ($this->{$property->name} instanceof ArraySerializableInterface) {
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

A Record Model, BasicModel extension. Special case when data record modification date and creation date
```php
use DateTime;
use DateTimeZone;
use Exception;

class RecordModel extends BaseModel {
    protected $tech_timezone;
    protected $tech_creation_date;
    protected $tech_modification_date;

    public function __construct(bool $init = false, string $timezone = "UTC") {
        $this->tech_timezone = new DateTimeZone($timezone);
        if ($init) {
            $this->initTechDate();
        }
    }

    public function initTechDate() {
        $this->setTechCreationDate();
        $this->setTechModificationDate();
    }

    public function setTechTimezone(string $timezone) : self {
        $this->tech_timezone = new DateTimeZone($timezone);
        return $this;
    }

    public function setTechCreationDate($date = null) : void {
        if (!$date instanceof DateTime) {
            if (is_null($date)) {
                $date = new DateTime("now", $this->tech_timezone);
            } else {
                $date = DateTime::createFromFormat("Y-m-d H:i:s", $date, $this->tech_timezone);
            }
        }
        $this->tech_creation_date = $date;
    }

    public function getTechCreationDate(bool $as_object = false, string $format = "Y-m-d H:i:s", string $timezone="UTC") {
        if ($timezone != $this->tech_creation_date->getTimezone()->getName()) {
            $this->tech_creation_date->setTimezone(new DateTimeZone($timezone));
        }

        if ($as_object) {
            return $this->tech_creation_date;
        }

        return $this->tech_creation_date->format($format);
    }

    public function setTechModificationDate($date = null) : void {
        if (!$date instanceof DateTime) {
            if (is_null($date)) {
                $date = new DateTime("now", $this->tech_timezone);
            } else {
                $date = DateTime::createFromFormat("Y-m-d H:i:s", $date, $this->tech_timezone);
            }
        }
        $this->tech_modification_date = $date;
    }

    public function getTechModificationDate(bool $as_object = false, string $format = "Y-m-d H:i:s", string $timezone="UTC") {
        if ($timezone != $this->tech_modification_date->getTimezone()->getName()) {
            $this->tech_modification_date->setTimezone(new DateTimeZone($timezone));
        }

        if ($as_object) {
            return $this->tech_modification_date;
        }

        return $this->tech_modification_date->format($format);
    }

    public function getArrayCopy() : array {
        $result = parent::getArrayCopy();
        unset($result["tech_timezone"]);
        $result["tech_creation_date"] = $this->getTechCreationDate();
        $result["tech_modification_date"] = $this->getTechModificationDate();
        return $result;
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