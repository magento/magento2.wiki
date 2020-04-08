# Magento 2.4.0 Delivery Rules

Due to the upcoming 2.4.0 Magento release, we introduce the rules that describe what type of changes will be delivered to 2.4.0 (Current 2.4-develop branch). 

All changes that violate the rules will be delivered to the 2.4.1 release and will be merged to 2.4-develop branch at May 1.

### The next changes are allowed to Magento 2.4.0:
* Bug fixes **(P0/P1, S0/S1)** scenarios (Each ready for a delivery bug fix is reviewed by Product Management team daily. If you think that some Pull Request is fixing P0/P1, S0/S1 scenarios, please highlight it and provide an explanation, why this scenario is P0/P1, S0/S1.)
* All changes in the tests (MFTF, Unit, Integration, etc.), that **do not affect testing framework**
* Refactoring that does not affect current functionality 
* Class Constructors cleanup, see example below (Code highlighted by bold can be removed): 
<pre>
class ExistingClass
{
    public function __construct(
        \Old\Dependency\Interface $oldDependency,
        \New\Dependency\Interface $newDependency <b>= null</b>
    ) {
        ...
        $this->newDependency = $newDependency <b>?: \Magento\Framework\App\ObjectManager::getInstance()->get(\New\Dependency\Interface::class);</b>
    }
}
</pre>

### Severity Ranking concept:
* **S0** - significant catastrophic impact. Issues like that are more critical than any expected behavior. It is the ability to highlight "FIRE" among critical issues. 
* **S1** - impact to the key product qualities
* **S2** - impact to the product qualities that makes the product more usable
* **S3** - impact to the product qualities that makes the product usable as best as possible 
* **S4** - impact that does not prevent or hinder functionality. 

### Priority Ranking concept:
* **P0** - The defect needs to be fixed right now, everything else can wait no matter what work already started.
* **P1** - Needs to be fixed before any other issues.
* **P2** - Should be fixed as early as possible
* **P3** - May be fixed according to the position in the backlog. This is the priority set as default.
* **P4** - We do not plan to do that in nearest time. Fixing can be deferred as a logical part of more important work. 