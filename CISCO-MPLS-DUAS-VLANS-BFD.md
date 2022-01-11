HUAWEI - CORE

bfd
ospf bfd enable
ospf bfd min-rx-interval 150
bfd all-interfaces min-rx-interval 150

#
interface Vlanif996
description l3_unc-marcilio-dias-olt-z-s11-p8
ip address 172.28.168.41 255.255.255.252
ospf network-type p2p
ospf bfd enable
ospf bfd min-rx-interval 150
mpls
mpls ldp
#

interface Vlanif997
description l3_unc-marcilio-dias-olt-z-s7-p7
ip address 172.28.168.45 255.255.255.252
ospf cost 100
ospf network-type p2p
mpls
mpls ldp
#

QUANDO FOR BACKBONE SW-CORE DIFERENTES 
PRECISA SER OUTRA ID DE AREA X.X.X.X NO OSPF