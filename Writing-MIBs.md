This page will show you how to write your own MIBs using the [System MIB](https://github.com/opensolutions/OSS_SNMP/blob/master/OSS/SNMP/MIBS/System.php) and the [Interface MIB](https://github.com/opensolutions/OSS_SNMP/blob/master/OSS/SNMP/MIBS/Iface.php) as an example. Ensure you have reviewed the [[Using MIBs]] page first.

## MIB Names and Locations

Generic MIBs defining standard functionality can be placed in `OSS/SNMP/MIBs`. Vendor specfic MIBs should be placed in their own directories (such as `OSS/SNMP/MIBs/Cisco/VTP`).

## MIB File Structure

All MIB files should define a license, a namespace and an appropriate class:

    <?php
    
    /*
        Copyright (c) 2012, Open Source Solutions Limited, Dublin, Ireland
        All rights reserved.
    
        Contact: Barry O'Donovan - barry (at) opensolutions (dot) ie
                 http://www.opensolutions.ie/
    
        This file is part of the OSS_SNMP package.
    
        Redistribution and use in source and binary forms, with or without
        modification, are permitted provided that the following conditions are met:
    
            * Redistributions of source code must retain the above copyright
              notice, this list of conditions and the following disclaimer.
            * Redistributions in binary form must reproduce the above copyright
              notice, this list of conditions and the following disclaimer in the
              documentation and/or other materials provided with the distribution.
            * Neither the name of Open Source Solutions Limited nor the
              names of its contributors may be used to endorse or promote products
              derived from this software without specific prior written permission.
    
        THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
        ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
        WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
        DISCLAIMED. IN NO EVENT SHALL <COPYRIGHT HOLDER> BE LIABLE FOR ANY
        DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
        (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
        LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND
        ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
        (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
        SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
    */
    
    namespace OSS\SNMP\MIBS;
    
    /**
     * A class for performing SNMP V2 queries on generic devices
     *
     * @copyright Copyright (c) 2012, Open Source Solutions Limited, Dublin, Ireland
     * @author Barry O'Donovan <barry@opensolutions.ie>
     */
    class System extends \OSS\SNMP\MIB
    {
        // ....
    }


Unless there are genuine reasons otherwise, all contributions of MIBs should be licensed as per the above *New BSD License*, or an equivalent BSD or MIT license. MIBs are small pieces of code and the GNU GPL or similar *copyleft* licenses. (NB - we are not anti-GPL, in fact one of our projects is licensed as GPL - see [ViMbAdmin](http://www.opensolutions.ie/open-source/vimbadmin)).


## Creating Simple Scalar 'get' Functionality

MIB files are really quite simply. Typically they define OID constants and functions to use these to query an SNMP host.

So, let's take the SNMP system contact as an example. Most / all SNMP implementations allow one to define the system contact such as the following in *net-snmpd*:

    syscontact Open Solutions NOC <noc@example.ie>

We would typically query this via *snmpget* as follows with the result:

    $ snmpget -On -v 2c -c public 127.0.0.1 .1.3.6.1.2.1.1.4.0
    .1.3.6.1.2.1.1.4.0 = STRING: "Open Solutions NOC <noc@example.ie>"


So, to build this functionality into our MIB we first define the OID:

        const OID_SYSTEM_UPTIME      = '.1.3.6.1.2.1.1.3.0';

and then create a properly documented function to query it:

    /**
     * Returns the system contact of the device
     *
     * @return string The system contact of the device
     */
    public function contact()
    {
        return $this->getSNMP()->get( self::OID_SYSTEM_CONTACT );
    }


And that's it! We can now use this system MIB in our PHP applications via:

    echo $snmpHost->useSystem()->contact();


## Creating Array / SNMP 'walk' Functionality

In most cases, we generally *walk* an OID to get multiple values - such as the number of octets all network interfaces have received. For this, we'll look at such an example in the [Interface MIB](https://github.com/opensolutions/OSS_SNMP/blob/master/OSS/SNMP/MIBS/Iface.php).

The relevant OID is:

        const OID_IF_IN_OCTETS               = '.1.3.6.1.2.1.2.2.1.10';

If we walked this on the command line, we'd get:

    $ snmpwalk -On -v 2c -c public 127.0.0.1 .1.3.6.1.2.1.2.2.1.10
    .1.3.6.1.2.1.2.2.1.10.1 = Counter32: 200805632
    .1.3.6.1.2.1.2.2.1.10.2 = Counter32: 292181999
    .1.3.6.1.2.1.2.2.1.10.3 = Counter32: 2185395302

A function for this would be:

    /**
     * Get an array of device interface in octets
     *
     * "The total number of octets received on the
     * interface, including framing characters."
     *
     * @return array The total number of octets received on interfaces
     */
    public function inOctets()
    {
        return $this->getSNMP()->walk1d( self::OID_IF_IN_OCTETS );
    }

which returns an array indexed by port ID (the last element in the OID as shown in the above *snmpwalk* output) containing the integer values:

    Array
    (
        [1] => 200805632
        [2] => 292181999
        [3] => 2185395302
    )


