# The Controller
In HMVCI, we'll give you 3 class extends instead of *CI_Controller*, which is *Api_Contrller*, *Public_Controller*, and *Private_Controller*. But again, without removing it, you could still using default extends, the *CI_Controller*, but you won't be able to use HMVCI feature completely. Such as, *Admin Sidebar*, which automatically collect the controller / class name that arranged as ordered list for sidebar purpose.

## RESTful Controller Class Extends
Using this extends and your engine could using restful api feature as server or client.
```
class Apps extends Api_Controller {
    public function __construct() {
        parent::__construct();
    }
    // the code
}
```

## Public Controller Class Extends

## Private Controller Class Extends