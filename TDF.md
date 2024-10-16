TDF is a data format / protocol that is used for Blaze communication. Structurally, it is similar to Protocol Buffers.

It has following syntax, which would be generated into proper C++ code:
```cpp
typedef EntityId BlazeId;

typedef string(64) GroupName;
typedef list<GroupName> GroupNameList;

bitfield EntitlementSearchFlag
{
    includePersonaLink : 1;
    includeUnlinked : 1;
};

class ListEntitlementsRequest
{
    [tag="buid"]
    BlazeId mBlazeId;

    [tag="gnls"]
    GroupNameList mGroupNameList;

    [tag="flag"]
    EntitlementSearchFlag mEntitlementSearchFlag;

    [tag="epsz"]
    uint16_t mPageSize;

    [tag="epsn"]
    uint16_t mPageNo;
};
```
During communication, TDF is "compressed", and has following structure:

- 3 bytes for the tag: `8B 5A 64` (BUID)
- 1 byte for the TDF type: `00` (Integer)
- ? bytes for the value itself: `A5 91 95 A2 B6 3A 96 79 21 01 01` (2988614757)
> see how integers are compressed [here](https://github.com/ploxxxy/tdf.js/blob/fe2451402866f389c5ef8914c8f127ddb4e7a691/src/utils.ts#L40)
- 1 byte for the null byte that defines the end of current TDF container

