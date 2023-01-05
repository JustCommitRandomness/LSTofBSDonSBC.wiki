# SBCs

<table>
<thead>
  <tr>
    <th>brand</th>
    <th></th>
    <th colspan="4">power</th>
    <th colspan="2">serial</th>
    <th colspan="3">boot </th>
    <th colspan="2"> RTC</th>
  </tr>
  <tr>
    <td></td><td></td>
    <td>V</td><td>A</td><td>conn</td><td>SigV</td>
    <td>settings</td><td>conn</td>
    <td>start</td><td>restart</td><td>special</td>
    <td></td><td>backup</td>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Libre Computer</td><td>AQML-S905X-CC-V10A</td>
    <td></td><td></td><td>microUSB</td><td></td>
    <td></td><td></td>
    <td></td><td></td><td>uboot button</td>
    <td></td><td></td>
  </tr>
  <tr>
    <td>Odroid</td><td>Xu4</td>
    <td>5</td><td>4</td><td>2.1x5.5 jack</td><td></td>
    <td>115200; 8N1; Xon</td><td>4 pin uart<br>(near usb)<br></td>
    <td>auto / power button<br></td><td>power button<br>(near USB)<br><br></td><td>sd / eMMC switch<br>(near HDMI)<br></td>
    <td></td><td></td>
  </td>
  </tr>
  <tr>
    <td rowspan=2>Pine64</td><td>Rock64 V3.0</td>
    <td>5</td><td>3</td><td>jack</td>
    <td></td><td></td>
    <td></td><td></td><td></td><td></td>
    <td></td><td></td>
  </tr>
  <tr>
    <td>Quartz64 356 V2.0</td>
    <td>5</td><td>3</td><td>1.35x2.5 jack</td><td>3.3</td>
    <td>1500000; 8n1; Xon</td><td>GPIO 6G/8T/10R</td>
    <td></td><td></td><td></td>
    <td>Y</td><td>Molex PicoBlade</td>
  </tr>
  <tr>
    <td rowspan="2">Radxa<br></td><td>Rock PI 4 plus V172(a)<br><br></td>
    <td></td><td></td><td>USB C</td>
    <td></td><td></td>
    <td></td><td></td><td></td><td></td>
    <td></td><td></td>
  </tr>
  <tr>
    <td>ToyBrick Rock 3A 1.31</td>
    <td></td><td></td><td>USB C</td>
    <td></td><td></td>
    <td></td><td></td><td></td><td></td>
    <td></td><td></td>
  </tr>
  <tr>
    <td>StarFive</td><td>VisionFive 2 V1.2A</td>
    <td></td><td></td><td>USB C</td><td></td>
    <td></td><td>GPIO 4G/6T/8R</td>
    <td></td><td></td><td>boot selector<br>(near GPIO 5/7)<br></td><td></td>
    <td></td><td></td>
  </tr>
  <tr>
    <td>Turris<br></td><td>Mox A</td>
    <td>12</td><td>3.5</td><td>2.1x5.5 jack</td><td>1.8</td>
    <td></td><td>GPIO 13T/14R/15-16G</td>
    <td></td><td></td><td>tiny button next to power jack<BR>JTAG pins</td>
    <td>Y</td><td>Soldered CR2032</td>
  </tr>
  
</tbody>
</table>

# CM Carriers
<table>
<thead>
  <tr>
    <th>brand</th>
    <th></th>
    <th colspan="3">power</th>
    <th colspan="2">serial</th>
    <th colspan="3">boot </th>
    <th colspan="2"> RTC</th>
  </tr>
  <tr>
    <td></td>
    <td></td>
    <td>V</td>
    <td>A</td>
    <td>conn</td>
    <td>settings</td>
    <td>conn</td>
    <td>start</td>
    <td>restart</td>
    <td>special</td>
    <td></td>
    <td>backup</td>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2">Bigtree tech</td><td rowspan="2">Pi4b Adapter</td>
    <td></td><td></td><td>USB C</td>
    <td rowspan="2"></td><td rowspan="2"></td>
    <td rowspan="2"></td><td rowspan="2"></td><td rowspan="2"></td>
    <td rowspan="2" colspan=2>N</td>
  </tr>
  <tr>
    <td></td><td></td><td>2 pin header</td>
  </tr>
  <tr>
    <td>KubeSail</td><td>PiBox Carrier</td>
    <td></td><td></td><td>USB C</td>
    <td></td><td></td>
    <td></td><td></td><td>off/on (behind&nbsp;HDMI)</td>
    <td></td><td></td>
  </tr>
  <tr>
    <td rowspan="3">Raspberry</td><td rowspan="3">PI compute module 4 IO Board</td>
    <td>12</td><td></td><td>2.1x5.5 jack</td>
    <td rowspan="3"></td><td rowspan="3"></td>
    <td rowspan="3"></td><td rowspan="3"></td><td rowspan="3">eMMC boot disable jumper<BR>EEPROM write disable jumper</td>
    <td rowspan="3">Y</td><td rowspan="3">CR2032 battery holder</td>
  </tr>
  <tr>
    <td>12</td><td></td><td rowspan=2>4 pin "ext_psu" header</td>
  </tr>
  <tr>
    <td>5</td><td></td>
  </tr>
  <tr>
    <td rowspan="3">Radxa</td><td rowspan="3">Rock3 compute module IO Board</td>
    <td>12</td><td></td><td>2.1x5.5 jack</td>
    <td rowspan="3"></td><td rowspan="3"></td>
    <td rowspan="3"></td><td rowspan="3"></td><td rowspan="3">recovery jumper near battery holder</td>
    <td rowspan="3">Y</td><td rowspan="3">battery holder</td>
  </tr>
  <tr>
    <td>12</td><td></td><td rowspan=2>4 pin "ext_psu" header</td>
  </tr>
  <tr>
    <td>5</td><td></td>
  </tr>
  <tr>
    <td>Waveshare</td><td>CM4 IO Base A</td>
    <td></td><td></td><td>USB C</td>
    <td></td><td></td>
    <td></td><td></td><td>off/on (behind&nbsp;HDMI)</td>
    <td></td><td></td>
  </tr>
</table>