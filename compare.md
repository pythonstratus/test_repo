SELECT tin, tpctrl, risk, arisk,
       ROUND(modelbucket(tin, tinfs, tintt, 0.28, 0.44, 0.15, caseind, totassd)) AS score
FROM   ent
WHERE  roid = 26133800   -- 2613-3800; filter however you normally do by assignment
ORDER  BY score DESC, tin;
