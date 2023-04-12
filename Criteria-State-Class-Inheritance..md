# Criteria State Class Inheritance.
Item | Description
-----|-------------
**File(s):** | `includes/base_state_citems.inc.php`
---
Criteria Class Inheritance.

- BaseCriteria
  - SingleElementCriteria
    - SignatureCriteria
    - SignatureClassificationCriteria
    - SignaturePriorityCriteria
    - AlertGroupCriteria
    - SensorCriteria
    - TCPFlagsCriteria
    - Layer4Criteria
  - MultipleElementCriteria
    - ProtocolFieldCriteria
      - IPFieldCriteria
      - TCPPortCriteria
      - TCPFieldCriteria
      - UDPPortCriteria
      - UDPFieldCriteria
      - ICMPFieldCriteria
    - TimeCriteria
    - IPAddressCriteria
    - DataCriteria