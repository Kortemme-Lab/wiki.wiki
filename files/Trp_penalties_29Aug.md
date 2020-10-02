---
title: Trp penalties 29Aug
permalink: /Trp_penalties_29Aug/
---

**TRP penalization & loop length**

I am planning to consider the TRP environment for penalization

Trp environment cutoff will be considered as in Rosetta extract from Rosetta make_pdb.cc

`if ( nb > 19 ) {`
`     atrb += (atrenergy(i)-atr_avg(aa,nb));`
`     repb += (repenergy(i)-rep_avg(aa,nb));`
`     tljb += (atrenergy(i)+repenergy(i)-tlj_avg(aa,nb));`
`     cbur += 1.0;`
`   } else if ( nb > 14 ) {`
`     atrm += (atrenergy(i)-atr_avg(aa,nb));`
`     repm += (repenergy(i)-rep_avg(aa,nb));`
`     tljm += (atrenergy(i)+repenergy(i)-tlj_avg(aa,nb));`
`     cmid += 1.0;`
`   } else {`
`     atrs += (atrenergy(i)-atr_avg(aa,nb));`
`     reps += (repenergy(i)-rep_avg(aa,nb));`
`     tljs += (atrenergy(i)+repenergy(i)-tlj_avg(aa,nb));`
`     csur += 1.0;`
`   }`
` }`

**Penalization criterion**

trp_penalty_surf = 0.9 when there are 14 or less neighbors trp_penalty_mid = 0.4; when the No of neighbors is within (14,19\] if there are more than 19 neighbors is considered buried and no penalization is performed Note: In case of multi-constraint design the TRP penalization is dependent on the No. of neighbors present e.g In struct1 and struct2 there are 12 and 17 neighbours, respectively, for a particular position then TRP penalty is 0.9 + 0.4