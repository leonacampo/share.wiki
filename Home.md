Welcome to the share wiki!
`
<fetch version="1.0" output-format="xml-platform" mapping="logical" distinct="false">
  <entity name="connection">
    <attribute name="record2roleid" />
    <attribute name="connectionid" />
    <attribute name="ava_bearerornomineeshares" />
    <attribute name="ava_percentageofshares" />
    <order attribute="record2roleid" descending="false" />
    <link-entity name="account" from="accountid" to="record2id" alias="a_c32a95ba45404ed495a6121a085d241f">
      <attribute name="name" />
      <attribute name="ava_badpress" />
      <attribute name="ava_sanctionshit" />
      <attribute name="ava_pepinvolvement" />
    </link-entity>
  </entity>
</fetch>
`