# 资源管理

## 资源统计
```
#!/bin/bash

total_mem="NULL"
free_mem="NULL"
core_num="NULL"
total_disk="NULL"
free_disk="NULL"
ip="NULL"

ip=`/sbin/ifconfig | awk -F':' '/inet addr/&&!/127.0.0.1/{split($2,_," ");print _[1]}' | head -1`

host=$(hostname)

if [ "$ip" == "" ];then
ip=$host
fi

#core_num
core_num=`cat /proc/cpuinfo | grep "processor" | wc -l`

#mem
#eval $(free -m | grep Mem | awk '{printf "total_mem=%d\nfree_mem=%d\n",$2,$2-$3+$6+$7}')
eval $(free -m | grep Mem | awk '{printf "total_mem=%d\nused_mem=%d\n",$2,$3-$6-$7}')
#disk
eval $(df | grep "/home$" | awk '{printf "total_disk=%d\nfree_disk=%d\n",($3+$4)/1024,$4/1024}')

echo "$ip $total_mem $used_mem $host $core_num $total_disk $free_disk"
```
> 例子
```
xx.xx.xx.xx 129046 36893 xxxxxxx.xx 12 2275428 2107870
xx.xx.xx.xx 129046 72287 xxxxxxx.xx 12 2275428 2052099
```