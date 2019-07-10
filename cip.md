 ip a | awk '/^[2-9]: / { print $0 }'

#!/bin/bash
DATE=`date +"%Y%m%d"`
#$(date +"%Y%m%d")
#NETWORKPATH="/etc/sysconfig/network-scripts"
NETWORKPATH="/tmp"

cat $NETWORKPATH/ifcfg-$1

#新增/取代
cat <<EOF >> $NETWORKPATH/ifcfg-$1
IPADDR=
NETMASK=
GATEWAY=
DNS1=
EOF

sed -i "/./!d" $NETWORKPATH/ifcfg-$1

echo "enter boot status : yes or no "
read BOOT

echo "enter bootproto status : static or dhcp"
read BOOTPR

if [ "$BOOTPR" == "static" ];then
    echo "enter ip adress"
    read IP
    echo "enter netmask"
    read MASK
    echo "enter gateway"
    read GW
    echo "enter nameserver"
    read DNS

    sed -i.$DATE "s/IPADDR=.*/IPADDR=$IP/" $NETWORKPATH/ifcfg-$1
    sed -i.$DATE "s/NETMASK=.*/NETMASK=$MASK/" $NETWORKPATH/ifcfg-$1
    sed -i.$DATE "s/GATEWAY=.*/GATEWAY=$GW/" $NETWORKPATH/ifcfg-$1
    sed -i.$DATE "s/DNS1=.*/DNS1=$DNS/" $NETWORKPATH/ifcfg-$1
    sed -i.$DATE "s/ONBOOT=.*/ONBOOT=$BOOT/" $NETWORKPATH/ifcfg-$1
    sed -i.$DATE "s/UUID/\#UUID/" $NETWORKPATH/ifcfg-$0
    sed -i.$DATE "s/BOOTPROTO=.*/BOOTPROTO=$BOOTPR/" $NETWORKPATH/ifcfg-$1

else
    cat $NETWORKPATH/ifcfg-$1
    # Delete lines that contain a pattern
    # sed '/debian/d' file
    #sed -i.$DATE "/IPADDR/d" $NETWORKPATH/ifcfg-$1
    #sed -i.$DATE "/NETMASK/d" $NETWORKPATH/ifcfg-$1
    #sed -i.$DATE "/GATEWAY/d" $NETWORKPATH/ifcfg-$1
    #sed -i.$DATE "/DNS1/d" $NETWORKPATH/ifcfg-$1

#    sed -i.$DATE "/IPADDR/d" ; "/NETMASK/d" ; "/GATEWAY/d" ; "/DNS1/d"  $NETWORKPATH/ifcfg-$1
#    sed -i.$DATE "/IPADDR/d ; /NETMASK/d ; /GATEWAY/d ; /DNS1/d"  $NETWORKPATH/ifcfg-$1
    sed -i.$DATE "/IPADDR/d ; /NETMASK/d ; /GATEWAY/d ; /DNS1/d ; s/ONBOOT=.*/ONBOOT=$BOOT/ ; \
                  s/UUID/\#UUID/ ; \
                  s/BOOTPROTO=.*/BOOTPROTO=dhcp/ "  $NETWORKPATH/ifcfg-$1

    #sed -i.$DATE “s/IPADDR=.*//” $NETWORKPATH/ifcfg-$0
    #sed -i.$DATE “s/NETMASK=.*//” $NETWORKPATH/ifcfg-$0
    #sed -i.$DATE “s/GATEWAY=.*//” $NETWORKPATH/ifcfg-$0
    #sed -i.$DATE “s/DNS1=.*//” $NETWORKPATH/ifcfg-$0
#    sed -i.$DATE "s/ONBOOT=.*/ONBOOT=$BOOT/" $NETWORKPATH/ifcfg-$1
#    sed -i.$DATE "s/UUID/\#UUID/" $NETWORKPATH/ifcfg-$1
#    sed -i.$DATE "s/BOOTPROTO=.*/BOOTPROTO=dhcp/" $NETWORKPATH/ifcfg-$1
    cat $NETWORKPATH/ifcfg-$1
fi

#diff $NETWORKPATH/ifcfg-$1 $NETWORKPATH/ifcfg-$1.$DATE




sed -i.$(date +"%Y%m%d") "s/BOOTPROTO=.*/BOOTPROTO=/g" ifcfg-ens192
-i 
直接寫入檔案
$(date +"%Y%m%d")
date +"%Y%m%d"產生今天日期，用$()是先執行內部指另，輸出結果。

sed "s/BOOTPROTO=.*/BOOTPROTO=/g" ifcfg-ens192.001 > ifcfg-ens192
沒有-i, 不寫入檔案，是在畫面輸出
加上 > 將修改結果產生新檔。
ifcfg-ens192.001 做為主要原始檔，不去做更改，只是比對後生成一個新檔。