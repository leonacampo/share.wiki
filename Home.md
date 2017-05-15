Connected to Contacts incl. connected from

<fetch version="1.0" output-format="xml-platform" mapping="logical" distinct="false">
  <entity name="connection">
    <attribute name="record2id" />
    <attribute name="record2roleid" />
    <attribute name="connectionid" />
    <attribute name="ava_controllinginfluence" />
    <attribute name="ava_percentageofshares" />
    <attribute name="ava_bearerornomineeshares" />
    <order attribute="record2id" descending="false" />
    <filter type="and">
      <condition attribute="record1id" operator="eq" uiname="Heavy Productions Inc." uitype="account" value="{E81976A1-3FDA-E511-80E3-3863BB352CD8}" />
    </filter>
    <link-entity name="contact" from="contactid" to="record2id" alias="aa">
      <attribute name="address1_postalcode" />
      <attribute name="address1_line2" />
      <attribute name="address1_line1" />
      <attribute name="address1_city" />
      <attribute name="ava_sanctionshit" />
      <attribute name="ava_politicallyexposedperson" />
      <attribute name="fullname" />
      <attribute name="ava_countryid" />
      <attribute name="ava_badpress" />
    </link-entity>
  </entity>
</fetch>

Connected to Contacts

<fetch version="1.0" output-format="xml-platform" mapping="logical" distinct="false">
  <entity name="connection">
    <attribute name="record2id" />
    <attribute name="record2roleid" />
    <attribute name="connectionid" />
    <attribute name="ava_controllinginfluence" />
    <attribute name="ava_percentageofshares" />
    <attribute name="ava_bearerornomineeshares" />
    <order attribute="record2id" descending="false" />
    <link-entity name="contact" from="contactid" to="record2id" alias="aa">
      <attribute name="address1_postalcode" />
      <attribute name="address1_line2" />
      <attribute name="address1_line1" />
      <attribute name="address1_city" />
      <attribute name="ava_sanctionshit" />
      <attribute name="ava_politicallyexposedperson" />
      <attribute name="fullname" />
      <attribute name="ava_countryid" />
      <attribute name="ava_badpress" />
    </link-entity>
  </entity>
</fetch>

Connected to Legal Entities

<fetch version="1.0" output-format="xml-platform" mapping="logical" distinct="false">
  <entity name="connection">
    <attribute name="record2id" />
    <attribute name="record2roleid" />
    <attribute name="connectionid" />
    <attribute name="ava_bearerornomineeshares" />
    <attribute name="ava_percentageofshares" />
    <order attribute="record2id" descending="false" />
    <link-entity name="account" from="accountid" to="record2id" alias="a_c32a95ba45404ed495a6121a085d241f">
      <attribute name="ava_sanctionshit" />
      <attribute name="ava_pepinvolvement" />
      <attribute name="ava_legalname" />
      <attribute name="ava_badpress" />
      <attribute name="name" />
      <attribute name="ava_stockexchangelisting" />
      <attribute name="ava_secondaryindustry" />
      <attribute name="ava_countryofincorporation" />
      <attribute name="ava_freefloat" />
      <attribute name="ava_stockexchange" />
    </link-entity>
  </entity>
</fetch>