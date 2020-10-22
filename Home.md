Welcome to the autodoorGrandStack wiki!

http://www.apcjones.com/arrows
```
<ul class="graph-diagram-markup" data-internal-scale="1" data-external-scale="1">
  <li class="node" data-node-id="0" data-x="-544.9857788085938" data-y="121.6187973022461">
    <span class="caption">:Seat</span><dl class="properties"><dt>id</dt><dd>ID!</dd><dt>step</dt><dd>Int!</dd><dt>isAvailable</dt><dd>Bool!</dd></dl></li>
  <li class="node" data-node-id="1" data-x="-203.702374458313" data-y="7.601753234863281">
    <span class="caption">Order</span><dl class="properties"><dt>item</dt><dd>[String]!</dd></dl></li>
  <li class="node" data-node-id="2" data-x="-248.01609802246094" data-y="-411.1575622558594">
    <span class="caption">:Person</span><dl class="properties"><dt>id</dt><dd>ID!</dd><dt>name</dt><dd>String!</dd><dt>email</dt><dd>String!</dd></dl></li>
  <li class="node" data-node-id="3" data-x="287.5935974121094" data-y="52.57183074951172">
    <span class="caption">Item</span><dl class="properties"><dt>id</dt><dd>ID!</dd><dt>name</dt><dd>String!</dd></dl></li>
  <li class="node" data-node-id="4" data-x="559" data-y="-333">
    <span class="caption">Recipe</span><dl class="properties"><dt>version</dt><dd>String!</dd></dl></li>
  <li class="node" data-node-id="5" data-x="-725.8504333496094" data-y="-372.29246520996094">
    <span class="caption">:Door</span><dl class="properties"><dt>id</dt><dd>ID!</dd><dt>isOn</dt><dd>Bool!</dd><dt>stateUpdatedAt</dt><dd>Datetime!</dd></dl></li>
  <li class="node" data-node-id="6" data-x="-818.8556804656982" data-y="-745.2676321268082">
    <span class="caption">:doorKey</span><dl class="properties"><dt>key</dt><dd>String!</dd><dt>createdAt</dt><dd>Datetime!</dd><dt>isUsed</dt><dd>Bool!</dd><dt>usedAt</dt><dd>Datetime!</dd></dl></li>
  <li class="relationship" data-from="1" data-to="0">
    <span class="type">ON</span>
  </li>
  <li class="relationship" data-from="1" data-to="3">
    <span class="type">HAS</span>
  </li>
  <li class="relationship" data-from="3" data-to="4">
    <span class="type">WITH</span>
  </li>
  <li class="relationship" data-from="2" data-to="4">
    <span class="type">REVIEW</span><dl class="properties"><dt>star</dt><dd>Int!</dd><dt>text</dt><dd>String!</dd></dl></li>
  <li class="relationship" data-from="2" data-to="5">
    <span class="type">OPEN</span><dl class="properties"><dt>openDoorAt</dt><dd>Datetime!</dd></dl></li>
  <li class="relationship" data-from="6" data-to="2">
    <span class="type">HAS_USER</span><dl class="properties"><dt>userLoginTime</dt><dd>Datetime!</dd></dl></li>
  <li class="relationship" data-from="2" data-to="1">
    <span class="type">MAKE</span>
  </li>
</ul>
```