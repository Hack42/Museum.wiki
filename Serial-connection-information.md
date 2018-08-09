<table>
    <tr>
        <th colspan=2>Circuit Type</td>
        <th colspan=3>RS-232C</td>
        <th colspan=3>RS-449</td>
        <th colspan=2>C.C.I.T.T Recommendation V.24</td>
        <th>Circuit Direction</td>
    </tr>
    <tr>
      <td colspan=2 rowspan=3>Common</td>
  <td>AB</td>
  <td>7</td>
  <td>Signal Ground</td>
  <td>SG</td>
  <td>1</td>
  <td>Signal Ground</td>
  <td>102</td>
  <td>Signal Ground</td>
  <td>-</td>
 </tr>
 <tr>
  <td>&nbsp;</td>
  <td></td>
  <td>&nbsp;</td>
  <td>SC</td>
  <td>37</td>
  <td>Send Common</td>
  <td>102a</td>
  <td>DTE Common</td>
  <td>To DCE</td>
 </tr>
 <tr>
  <td>&nbsp;</td>
  <td>&nbsp;</td>
  <td>&nbsp;</td>
  <td>RC</td>
  <td>20</td>
  <td>Receive Common</td>
  <td>102b</td>
  <td>DCE Common</td>
  <td>From DCE</td>
 </tr>
 <tr>
  <td colspan=2 rowspan=4>Control</td>
  <td>&nbsp;</td>
  <td>&nbsp;</td>
  <td>&nbsp;</td>
  <td>IS</td>
  <td>28</td>
  <td>Terminal In Service</td>
  <td>&nbsp;</td>
  <td>&nbsp;</td>
  <td>To DCE</td>
 </tr>
 <tr>
  <td>CE</td>
  <td>22</td>
  <td>Ring Indicator</td>
  <td>IC</td>
  <td>15</td>
  <td>Incoming Call</td>
  <td>125</td>
  <td>Calling Indicator</td>
  <td>From DCE</td>
 </tr>
 <tr>
  <td>CD</td>
  <td>20</td>
  <td>Data Terminal Ready</td>
  <td>TR</td>
  <td>12,30</td>
  <td>Terminal Ready</td>
  <td>108/2</td>
  <td>Data Terminal Ready</td>
  <td>To DCE</td>
 </tr>
 <tr>
  <td>CC</td>
  <td>6</td>
  <td>Data Set Ready</td>
  <td>DM</td>
  <td>11,29</td>
  <td>Data Mode</td>
  <td>107</td>
  <td>Data Set Ready</td>
  <td>From DCE</td>
 </tr>
 <tr>
  <td rowspan=2>Data</td>
  <td rowspan=13>Primary channel</td>
  <td>BA</td>
  <td>2</td>
  <td>Transmitted Data</td>
  <td>SD</td>
  <td>4,22</td>
  <td>Send Data</td>
  <td>103</td>
  <td>Transmitted Data</td>
  <td>To DCE</td>
 </tr>
 <tr>
  <td>BB</td>
  <td>3</td>
  <td>Received Data</td>
  <td>RD</td>
  <td>5,24</td>
  <td>Receive Data</td>
  <td>104</td>
  <td>Received Data</td>
  <td>From DCE</td>
 </tr>
 <tr>
  <td rowspan=3>Timing</td>
  <td>DA</td>
  <td>24</td>
  <td>Transmitter Signal Element Timing (DTE Source)</td>
  <td>TT</td>
  <td>17,35</td>
  <td>Terminal Timing</td>
  <td>113</td>
  <td>Transmitter Signal Element Timing (DTE Source)</td>
  <td>To DCE</td>
 </tr>
 <tr>
  <td>DB</td>
  <td>15</td>
  <td>Transmitter Signal Element Timing (DCE Source)</td>
  <td>ST</td>
  <td>5,23</td>
  <td>Send Timing</td>
  <td>114</td>
  <td>Transmitter Signal Element Timing (DCE Source)</td>
  <td>From DCE</td>
 </tr>
 <tr>
  <td>DD</td>
  <td>17</td>
  <td>Receiver Signal Element Timing</td>
  <td>RT</td>
  <td>8,26</td>
  <td>Receive Timing</td>
  <td>115</td>
  <td>Receiver Signal Element Timing (DCE Source)</td>
  <td>From DCE</td>
 </tr>
 <tr>
  <td rowspan=8>Control</td>
  <td>CA</td>
  <td>4</td>
  <td>Request To Send</td>
  <td>RS</td>
  <td>7,25</td>
  <td>Request To Send</td>
  <td>105</td>
  <td>Request To Send</td>
  <td>To DCE</td>
 </tr>
 <tr>
  <td>CB</td>
  <td>5</td>
  <td>Clear To Send</td>
  <td>CS</td>
  <td>9,27</td>
  <td>Clear To Send</td>
  <td>108</td>
  <td>Ready For Sending</td>
  <td>From DCE</td>
 </tr>
 <tr>
  <td>CF</td>
  <td>8</td>
  <td>Received Line Signal Detector</td>
  <td>RR</td>
  <td>13,31</td>
  <td>Receiver Ready</td>
  <td>109</td>
  <td>Data Channel Received Line Signal Detector</td>
  <td>From DCE</td>
 </tr>
 <tr>
  <td>CG</td>
  <td>21</td>
  <td>Signal Quality Detector</td>
  <td>SQ</td>
  <td>33</td>
  <td>Signal Quality</td>
  <td>110</td>
  <td>Data Signal Quality Detector</td>
  <td>From DCE</td>
 </tr>
 <tr>
  <td>&nbsp;</td>
  <td></td>
  <td>&nbsp;</td>
  <td>NS</td>
  <td>34</td>
  <td>New Signal</td>
  <td>&nbsp;</td>
  <td>&nbsp;</td>
  <td>To DCE</td>
 </tr>
 <tr>
  <td>&nbsp;</td>
  <td></td>
  <td>&nbsp;</td>
  <td>SF</td>
  <td>16</td>
  <td>Select Frequency</td>
  <td>126</td>
  <td>Select Transmit Frequency</td>
  <td>To DCE</td>
 </tr>
 <tr>
  <td>CH</td>
  <td>23</td>
  <td>Data Signal Rate Selector (DTE Source)</td>
  <td>SR</td>
  <td>16</td>
  <td>Signaling Rate Selector</td>
  <td>111</td>
  <td>Data Signal Rate Selector (DTE Source)</td>
  <td>To DCE</td>
 </tr>
 <tr>
  <td>CI</td>
  <td>23</td>
  <td>Data Signal Rate (DCE Source)</td>
  <td>SI</td>
  <td>2</td>
  <td>Signaling Rate Indicator</td>
  <td>112</td>
  <td>Data Signal Rate (DCE Source)</td>
  <td>From DCE</td>
 </tr>
 <tr>
  <td rowspan=2>Data</td>
  <td rowspan=5>Secondary channel</td>
  <td>SBA</td>
  <td>14</td>
  <td>Secondary Transmitted Data</td>
  <td>SSD</td>
  <td>3*</td>
  <td>Secondary Send Data</td>
  <td>118</td>
  <td>Transmitted Backward Channel Data</td>
  <td>To DCE</td>
 </tr>
 <tr>
  <td>SBB</td>
  <td>16</td>
  <td>Secondary Received Data</td>
  <td>SRD</td>
  <td>4*</td>
  <td>Secondary Receive Data</td>
  <td>119</td>
  <td>Receved Backward Channel Data</td>
  <td>From DCE</td>
 </tr>
 <tr>
  <td rowspan=3>Control</td>
  <td>SCA</td>
  <td>19</td>
  <td>Secondary Request To Send</td>
  <td>SRS</td>
  <td>7*</td>
  <td>Secondary Request To Send</td>
  <td>120</td>
  <td>Transmit Backward Channel Line Signal</td>
  <td>To DCE</td>
 </tr>
 <tr>
  <td>SCB</td>
  <td>13</td>
  <td>Secondary Clear To Send</td>
  <td>SCS</td>
  <td>8*</td>
  <td>Secondary Clear To Send</td>
  <td>121</td>
  <td>Backward Channel Ready</td>
  <td>From DCE</td>
 </tr>
 <tr>
  <td>SCF</td>
  <td>12</td>
  <td>Secondary Received Line Signal Detector</td>
  <td>SRR</td>
  <td>2*</td>
  <td>Secondary Receiver Ready</td>
  <td>122</td>
  <td>Backward Channel Received Line Signal Detector</td>
  <td>From DCE</td>
 </tr>
 <tr>
  <td colspan=2 rowspan=3>Control</td>
  <td>&nbsp;</td>
  <td>&nbsp;</td>
  <td>&nbsp;</td>
  <td>LL</td>
  <td>10</td>
  <td>Local Loopback</td>
  <td>141</td>
  <td>Local Loopback</td>
  <td>To DCE</td>
 </tr>
 <tr>
  <td>&nbsp;</td>
  <td></td>
  <td>&nbsp;</td>
  <td>RL</td>
  <td>14</td>
  <td>Remote Loopback</td>
  <td>140</td>
  <td>Remote Loopback</td>
  <td>To DCE</td>
 </tr>
 <tr>
  <td>&nbsp;</td>
  <td>&nbsp;</td>
  <td>&nbsp;</td>
  <td>TM</td>
  <td>18</td>
  <td>Test Mode</td>
  <td>142</td>
  <td>Test Mode</td>
  <td>From DCE</td>
 </tr>
 <tr>
  <td colspan=2 rowspan=2>Control</td>
  <td>&nbsp;</td>
  <td>&nbsp;</td>
  <td>&nbsp;</td>
  <td>SSD</td>
  <td>32</td>
  <td>Select Standby</td>
  <td>116</td>
  <td>Select Standby</td>
  <td>To DCE</td>
 </tr>
 <tr>
  <td>&nbsp;</td>
  <td>&nbsp;</td>
  <td>&nbsp;</td>
  <td>SB</td>
  <td>36</td>
  <td>Standby Indicator</td>
  <td>117</td>
  <td>Standby Indicator</td>
  <td>From DCE</td>
 </tr>
</table>