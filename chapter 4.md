
/* =============================================================================
Chapter 4 — Data cleaning pipeline (SQL Server)

Key outputs created in this script:
- ##HES_C61            : earliest HES prostate cancer date (ICD10 C61*)
- ##CPRD_C61           : earliest CPRD prostate cancer date (medcodes)
- ##NCRAS_totalC61     : earliest NCRAS prostate cancer date (C61)
- ##gleason            : NCRAS Gleason + stage + earliest dx date (cohort1)
- ##total_C61          : combined first diagnosis (NCRAS first, else earliest HES/CPRD)
- ##CPRD               : base CPRD patient table with dates + imd + region
- ##CPRD_men           : men only
- ##CPRDoneyear        : men with >= 1 year follow-up
- ##CPRDoneyear_cancer : cohort with diagnosis joined on
- ##CPRD_final         : final cohort with incident outcome within follow-up
- ##psa_tests          : PSA tests (2000–2018) censored at diagnosis/end
- ##validpsa           : PSA tests restricted to [enterdate, enddate]
- ##CPRD_ethnicity     : CPRD ethnicity (most recent obsdate)
- ##HES_ethnicity      : HES ethnicity (most common; ties random)
- kc_psa.psa_symptoms1 : symptom records within 0–90 days before PSA

============================================================================= */

--------------------------------------------------------------------------------
-- 0) baseline count 
--------------------------------------------------------------------------------
SELECT count (distinct patid) from [CPRD_Blotted].[dbo].[Patient]

--------------------------------------------------------------------------------
-- 1) HES prostate cancer diagnosis sources (ICD10 C61*) -> ##HES_C61
--------------------------------------------------------------------------------
--HES diagnosis episodes
SELECT *
into ##epi
  FROM [CPRD_Blotted].[dbo].[e_aurum_hes_diagnosis_epi_22_001798_dm_em]
  where icd  like 'C61%'

  --HES diagnosis hospital
  SELECT *
  into ##hosp
  FROM [CPRD_Blotted].[dbo].[e_aurum_hes_diagnosis_hosp_22_001798_dm_em]
    where icd  like 'C61%'

--HES PRimary diagnosis 
SELECT *
into ##prim
  FROM [CPRD_Blotted].[dbo].[e_aurum_hes_primary_diag_hosp_22_001798_dm_em]
  where icd_primary like 'C61%'

  --HES clinical (OP) — you extract this, but do not use it in ##HES_C61 below
SELECT *
into ##clinical
  FROM [CPRD_Blotted].[dbo].[e_aurum_hesop_clinical_22_001798_dm_em]
  where (diag_01 like 'C61%' ) or (diag_02 like 'C61%' ) or (diag_03 like 'C61%' ) or (diag_04 like 'C61%' ) or
  (diag_05 like 'C61%' ) or (diag_06 like 'C61%' ) or (diag_07 like 'C61%' ) or (diag_08 like 'C61%' ) or
  (diag_09 like 'C61%' ) or (diag_10 like 'C61%' ) or (diag_11 like 'C61%' ) or (diag_12 like 'C61%' ) 


  --CAUSE OF DEATH ONS (mentions C61*) — QC extract (not used downstream here)
  SELECT *
  FROM [CPRD_Blotted].[dbo].[e_aurum_death_patient_22_001798_dm]
  where (casuse like 'C61%' )or (casuse1 like 'C61%' )or (casuse2 like 'C61%' )or (casuse3 like 'C61%' )or 
  (casuse4 like 'C61%' )or (casuse5 like 'C61%' )or (casuse6 like 'C61%' )or (casuse7 like 'C61%' )or 
  (casuse8 like 'C61%' )or (casuse9 like 'C61%' )or (casuse10 like 'C61%' )or (casuse11 like 'C61%' )or 
  (casuse12 like 'C61%' )or (casuse13 like 'C61%' )or (casuse14 like 'C61%' )or (casuse15 like 'C61%' )

  -- QC (you had this UNION chain in your snippet; kept as-is)
  SELECT  * from ##clinical 

  union all 
  SELECT e_patid, epistart as cancer_date from ##epi 
  union all 
  SELECT e_patid, admidate as cancer_date from ##hosp 
  union all 
  SELECT e_patid, admidate as cancer_date from ##prim 

  -- Patient-level earliest HES prostate cancer date
  drop table  ##HES_C61
  SELECT e_patid as patid, MIN(cancer_date) AS min_cancer_date
  into ##HES_C61
FROM (
    SELECT e_patid, epistart AS cancer_date FROM ##epi
    UNION ALL
    SELECT e_patid, admidate AS cancer_date FROM ##hosp
    UNION ALL
    SELECT e_patid, admidate AS cancer_date FROM ##prim
) AS combined_data
GROUP BY e_patid;

SELECT * from ##HES_C61
order by 1

--------------------------------------------------------------------------------
-- 2) CPRD prostate cancer diagnosis (medcodes) -> ##CPRD_C61
--------------------------------------------------------------------------------
SELECT distinct (patid), min (obsdate) as min_cancer_diagnosis 
into ##CPRD_C61
from [CPRD_Blotted].[dbo].[Observation]
where medcodeid in
('5352541000006110'
,'5352561000006114'
,'5352571000006119'
,'6052511000006110'
,'6052531000006116'
,'6052541000006114'
,'1490806016'
,'6331111000006112'
,'1490807013'
,'6331141000006111'
,'1488634012'
,'722361000006115'
,'6616721000006113'
,'6616731000006111'
,'6616751000006116'
,'6616761000006119'
,'1227569012'	  
,'1717461000000112'
,'7085791000006110'
,'906971000006110')
group by patid

SELECT * from ##CPRD_C61 where patid = '100157851009'

--------------------------------------------------------------------------------
-- 3) NCRAS prostate cancer diagnosis + Gleason -> ##NCRAS_totalC61, ##gleason
--------------------------------------------------------------------------------
drop table ##NCRAS_C61_group1
SELECT distinct e_PATid, Site_ICD10_o2_3Char, min (DiagnosisDateBest) min_diagnosis
into ##NCRAS_C61_group1
  FROM [CPRD_Blotted].[dbo].[Aurum_CR_Tumour_Cohort1_22_001798]
  where Site_ICD10_o2_3Char like 'C61%'
  group by e_PatId, Site_ICD10_o2_3Char

  SELECT distinct e_PATid, Site_ICD10_o2_3Char, min (DiagnosisDateBest) min_diagnosis
into ##NCRAS_C61_group2
  FROM [CPRD_Blotted].[dbo].[Aurum_CR_Tumour_Cohort2_22_001798]
  where Site_ICD10_o2_3Char like 'C61%' 
  group by e_PatId, Site_ICD10_o2_3Char

  SELECT count (distinct e_patid) from ##NCRAS_C61_group2

SELECT e_PATid, Site_ICD10_o2_3Char, min_diagnosis
INTO ##NCRAS_C61_1
From (
SELECT e_PATid, Site_ICD10_o2_3Char, min_diagnosis
FROM ##NCRAS_C61_group1
UNION 
SELECT e_PATid, Site_ICD10_o2_3Char, min_diagnosis
FROM ##NCRAS_C61_group2 ) as combined

-- NOTE: this references ##NCRAS_totalC61 before it is created; kept as-is
SELECT  e_Patid, count (*)
from ##NCRAS_totalC61
group by e_Patid
HAVING COUNT (*) > 1

SELECT * from 
##NCRAS_C61_1 
where e_Patid in ('1625354951217'
,'908201950110'
,'855810850092'
,'1169128050140'
,'631772250176'
,'644711851296'
,'1214344351186'
,'2691925650844'
,'1014452151044') 
order by 1

SELECT distinct e_PATid as patid, min (min_diagnosis) as min_cancer_date
into ##NCRAS_totalC61
from ##NCRAS_C61_1 
group by  e_PATid

SELECT distinct e_PatId as patid, Stage_Best, Gleason_Primary, Gleason_Secondary, Gleason_Combined, min (DiagnosisDateBest) min_ncras_diagnosis
into ##gleason
  FROM [CPRD_Blotted].[dbo].[Aurum_CR_Tumour_Cohort1_22_001798]
  where Site_ICD10_o2_3Char like 'C61%'
  group by e_PatId, Stage_Best, Gleason_Primary, Gleason_Secondary, Gleason_Combined

  SELECT count (distinct patid) from ##gleason

--------------------------------------------------------------------------------
-- 4) Build base CPRD cohort -> ##CPRD
--------------------------------------------------------------------------------

-- QC: you had these counts; kept as-is (will error if ##CPRD not yet exists)
SELECT count (*) from ##CPRD -- 28,462,369 
SELECT count (*) from ##CPRD -- 28,462,369

SELECT
    c.patid,
    c.pracid,
    c.gender,
    c.yob,
    c.regstartdate AS cprd_start_date,
    c.regenddate AS cprd_end_date,
    c.cprd_ddate,
    d.lcd AS cprd_lcd,
    f.dod AS ons_ddate,
	g.min_ddate_hes as hes_ddate,
    e.e2019_imd_20 AS imd,
    d.region,
	CAST(CONCAT(c.yob, '-07-01') AS DATE) as kc_birthday 
	INTO ##CPRD
FROM
    [CPRD_Blotted].[dbo].[Patient] c
JOIN
    [CPRD_Blotted].[dbo].[Practice] d ON c.pracid = d.pracid
JOIN
    [CPRD_Blotted].[dbo].[e_aurum_patient_2019_imd_22_001798] e ON c.patid = e.e_patid
LEFT JOIN
    [CPRD_Blotted].[dbo].[e_aurum_death_patient_22_001798_dm] f ON c.patid = f.e_patid
LEFT JOIN  ##HES_dod g on g.e_patid = c.patid 

-- make overall_ddate 
ALTER TABLE ##CPRD
ADD overall_ddate AS (
    CASE 
        WHEN ons_ddate IS NOT NULL THEN ons_ddate
        WHEN hes_ddate IS NOT NULL AND cprd_ddate IS NOT NULL THEN CASE
            WHEN hes_ddate < cprd_ddate THEN hes_ddate
            ELSE cprd_ddate
        END
        WHEN hes_ddate IS NOT NULL THEN hes_ddate
        ELSE cprd_ddate
    END
);

SELECT count (distinct pracid) from ##CPRD -- 1442 
SELECT * from ##CPRD where cprd_lcd is null and overall_ddate is null and cprd_end_date is null 

ALTER TABLE ##CPRD ADD enddate date;

UPDATE c
SET enddate = v.enddate
FROM ##CPRD AS c
CROSS APPLY (
  SELECT MIN(d) AS enddate
  FROM (VALUES
          (c.cprd_end_date),
          (c.cprd_lcd),
          (c.overall_ddate),
          (CAST('2018-12-31' AS date))
       ) AS dd(d)
) AS v;

ALTER TABLE ##CPRD ADD enterdate date;

UPDATE cy
SET enterdate = v.enterdate
FROM ##CPRD AS cy
CROSS APPLY (SELECT DATEADD(year, 18, cy.kc_birthday) AS bday18) AS x
CROSS APPLY (
  SELECT MAX(d) AS enterdate
  FROM (VALUES
          (cy.cprd_start_date),
          (CAST('2000-01-01' AS date)),
          (x.bday18)
       ) AS dates(d)
) AS v;

SELECT * From ##CPRD where  enterdate >= enddate and gender = '1';

drop table ##CPRD_men
SELECT * into ##CPRD_men 
from ##CPRD 
where gender = '1'

SELECT * from ##CPRD_men where yob >= 2001
SELECT * from ##CPRD_men where datediff(day, enterdate, enddate) < 365
SELECT * from ##CPRDoneyear where yob > 2000

SELECT * into ##CPRDoneyear from ##CPRD_men  
where DATEDIFF(day, enterdate, enddate) >= 365

SELECT count(*) from ##CPRDoneyear -- 10,289,802

--------------------------------------------------------------------------------
-- 5) Combined first diagnosis date across NCRAS/HES/CPRD -> ##total_C61
--------------------------------------------------------------------------------
SELECT
    COALESCE(n.patid, h.patid, c.patid) AS patid,
    CASE 
        WHEN n.min_diagnosis IS NOT NULL 
             THEN n.min_diagnosis
        WHEN h.min_cancer_date IS NOT NULL 
             AND c.min_cancer_diagnosis IS NOT NULL 
             THEN CASE WHEN h.min_cancer_date <= c.min_cancer_diagnosis 
                       THEN h.min_cancer_date 
                       ELSE c.min_cancer_diagnosis END
        WHEN h.min_cancer_date IS NOT NULL 
             THEN h.min_cancer_date
        WHEN c.min_cancer_diagnosis IS NOT NULL 
             THEN c.min_cancer_diagnosis
        ELSE NULL
    END AS first_diagnosis
INTO ##total_C61
FROM (
    SELECT e_patid AS patid, min_diagnosis 
    FROM ##NCRAS_C61_group2
) n
FULL OUTER JOIN ##HES_C61 h   ON h.patid = n.patid
FULL OUTER JOIN ##CPRD_C61 c  ON c.patid = COALESCE(n.patid, h.patid)
WHERE (
        CASE 
            WHEN n.min_diagnosis IS NOT NULL THEN n.min_diagnosis
            WHEN h.min_cancer_date IS NOT NULL AND c.min_cancer_diagnosis IS NOT NULL
                 THEN CASE WHEN h.min_cancer_date <= c.min_cancer_diagnosis 
                           THEN h.min_cancer_date 
                           ELSE c.min_cancer_diagnosis END
            WHEN h.min_cancer_date IS NOT NULL THEN h.min_cancer_date
            WHEN c.min_cancer_diagnosis IS NOT NULL THEN c.min_cancer_diagnosis
            ELSE NULL
        END
      ) BETWEEN '2000-01-01' AND '2018-12-31';

drop table ##CPRD_18_cancer
SELECT 
    c.*,
    t.first_diagnosis
	into ##CPRDoneyear_cancer
FROM ##CPRDoneyear c
LEFT JOIN ##total_C61 t
    ON c.patid = t.patid;

SELECT top 10* from ##CPRDoneyear_cancer where first_diagnosis > enddate 

drop table ##CPRD_final
IF OBJECT_ID('tempdb..##CPRD_final','U') IS NOT NULL DROP TABLE ##CPRD_final;

SELECT
    c.*,
    CASE 
        WHEN t.first_diagnosis IS NOT NULL
             AND t.first_diagnosis >= c.enterdate
             AND t.first_diagnosis <= c.enddate
        THEN t.first_diagnosis
        ELSE NULL
    END AS first_diagnosis1,
    CASE 
        WHEN t.first_diagnosis IS NOT NULL
             AND t.first_diagnosis >= c.enterdate
             AND t.first_diagnosis <= c.enddate
        THEN 1 ELSE 0
    END AS prostate_cancer
INTO ##CPRD_final
FROM ##CPRDoneyear_cancer c
LEFT JOIN ##total_C61 t
  ON c.patid = t.patid
WHERE NOT (t.first_diagnosis IS NOT NULL AND t.first_diagnosis < c.enterdate);

SELECT count (*) 
from ##CPRD_final
where first_diagnosis is not null 

--------------------------------------------------------------------------------
-- 6) PSA extraction + dedup -> ##psa_tests, ##validpsa
--------------------------------------------------------------------------------
drop table ##psa_tests

SELECT DISTINCT
    cf.patid,
    cf.yob,
    cf.pracid,
    a.obsdate AS psa_date,
    a.value,
    a.numunitid,
    b.Term,
    CAST(CONCAT(cf.yob, '-07-01') AS date) AS kc_birthday
INTO ##psa_tests
FROM ##CPRD_final AS cf
JOIN [CPRD_Blotted].[dbo].[Observation] AS a
  ON a.patid = cf.patid
JOIN [CPRD_Lookups_Blotted].[dbo].[EMISMedicalDictionary] AS b
  ON a.medcodeid = b.medcodeid
LEFT JOIN [CPRD_Lookups_Blotted].[dbo].[NumUnit] AS e
  ON e.numunitid = a.numunitid
WHERE a.medcodeid IN (
  '258297014','258298016','499600012','1227407014','203251000006119',
  '301581000006117','1061061000000114','1822111000006119','1890971000006115',
  '2337391000000118','2362661000000113','3532361000006114','3532371000006119',
  '3532381000006116','3532391000006118','4078821000006110','4078831000006113',
  '6564621000006116','8323551000006111','8323561000006113','8411821000006115'
)
  AND a.obsdate BETWEEN '2000-01-01' AND '2018-12-31'
  AND cf.gender = 1
  AND a.value IS NOT NULL
  AND a.obsdate <= COALESCE(cf.first_diagnosis1, cf.enddate);

SELECT count  (distinct patid) from ##psa_tests

SELECT distinct patid, psa_date, COUNT(*) as num_entries
FROM ##psa_tests
GROUP BY patid, psa_date
HAVING COUNT(*) > 1
order by 3

SELECT * from ##psa_tests where value < 0.1

drop table #groups_with_nonzero
SELECT patid, psa_date
INTO #groups_with_nonzero
FROM ##psa_tests
GROUP BY patid, psa_date
HAVING 
    SUM(CASE WHEN value > 0 THEN 1 ELSE 0 END) > 0
AND SUM(CASE WHEN value = 0 THEN 1 ELSE 0 END) > 0;

DELETE t
FROM ##psa_tests t
JOIN #groups_with_nonzero g
  ON g.patid = t.patid AND g.psa_date = t.psa_date
WHERE t.value = 0.000;

SELECT @@ROWCOUNT AS zeros_deleted;

drop table #groups_pref_and_null
SELECT patid, psa_date
INTO #groups_pref_and_null
FROM ##psa_tests
GROUP BY patid, psa_date
HAVING 
    SUM(CASE WHEN numunitid IN ('283','233','230','193','454','1897','1625','666','1185') THEN 1 ELSE 0 END) > 0
AND SUM(CASE WHEN numunitid IS NULL THEN 1 ELSE 0 END) > 0;

DELETE t
FROM ##psa_tests AS t
JOIN #groups_pref_and_null AS g
  ON g.patid = t.patid AND g.psa_date = t.psa_date
WHERE t.numunitid IS NULL;

SELECT @@ROWCOUNT AS null_unit_rows_deleted;

WITH d AS (
  SELECT
    *,
    ROW_NUMBER() OVER (
      PARTITION BY patid, psa_date, value
      ORDER BY (SELECT 0)
    ) AS rn
  FROM ##psa_tests
)
DELETE FROM d
WHERE rn > 1;

SELECT @@ROWCOUNT AS rows_deleted;

drop table #groups_pref_vs_other
SELECT patid, psa_date
INTO #groups_pref_vs_other
FROM ##psa_tests
GROUP BY patid, psa_date
HAVING 
    SUM(CASE WHEN numunitid IN (283,233,230,193,454,1897,1625,666,1185) THEN 1 ELSE 0 END) > 0
AND SUM(CASE WHEN numunitid IS NOT NULL 
              AND numunitid NOT IN (283,233,230,193,454,1897,1625,666,1185) THEN 1 ELSE 0 END) > 0;

DELETE t
FROM ##psa_tests AS t
JOIN #groups_pref_vs_other AS g
  ON g.patid = t.patid AND g.psa_date = t.psa_date
WHERE t.numunitid IS NOT NULL
  AND t.numunitid NOT IN (283,233,230,193,454,1897,1625,666,1185);

SELECT @@ROWCOUNT AS non_preferred_unit_rows_deleted;

;WITH RankedTests AS (
    SELECT
        *,
        COUNT(*) OVER (PARTITION BY patid, psa_date) AS cnt,
        ROW_NUMBER() OVER (PARTITION BY patid, psa_date ORDER BY value) AS rn_value,
        ROW_NUMBER() OVER (PARTITION BY patid, psa_date ORDER BY NEWID()) AS rn_random
    FROM ##psa_tests
)
, Marked AS (
    SELECT *,
        CASE
            WHEN cnt = 3 AND rn_value = 2 THEN 1
            WHEN cnt <> 3 AND rn_random = 1 THEN 1
            ELSE 0
        END AS keep_flag
    FROM RankedTests
)
DELETE FROM Marked WHERE keep_flag = 0;

SELECT @@ROWCOUNT AS rows_deleted;

SELECT count (distinct patid) from ##psa_tests
SELECT top 1 * from ##psa_tests

drop table ##validpsa
SELECT  a.patid, a.pracid, cprd_start_date, enddate, enterdate, first_diagnosis1,
prostate_cancer, eth1, fh, region_label, age_entry_cat, psa_date, value, age_entry, a.kc_birthday
into ##validpsa 
from ##CPRD_final a 
join ##psa_tests b on a.patid = b.patid  
where psa_date >= enterdate and psa_date <= enddate

SELECT count (*) From ##validpsa

--------------------------------------------------------------------------------
-- 7) Gleason “min per patient” table -> ##gleason_min
--------------------------------------------------------------------------------
IF OBJECT_ID('tempdb..##gleason_min','U') IS NOT NULL DROP TABLE ##gleason_min;

WITH ranked AS (
  SELECT
      g.*,
      ROW_NUMBER() OVER (
        PARTITION BY g.patid
        ORDER BY 
          g.min_ncras_diagnosis ASC,
          CASE WHEN g.Stage_Best       IS NULL THEN 1 ELSE 0 END,
          CASE WHEN g.Gleason_Primary  IS NULL THEN 1 ELSE 0 END
      ) AS rn
  FROM ##gleason g
)
SELECT
    patid,
    min_ncras_diagnosis,
    Stage_Best,
    Gleason_Primary,
    Gleason_Secondary,
    Gleason_Combined,
    rn
INTO ##gleason_min
FROM ranked
WHERE rn = 1;

--------------------------------------------------------------------------------
-- 8) Family history + region label 
--------------------------------------------------------------------------------
ALTER TABLE ##CPRD_final
ADD fh NVARCHAR(3);

UPDATE ##CPRD_final
SET fh = 0;

UPDATE a
SET a.fh = 1
FROM ##CPRD_final a
JOIN [CPRD_Blotted].[dbo].[Observation] b ON a.patid = b.patid
WHERE b.medcodeid = '2533391019';

ALTER TABLE ##CPRD_final ADD region_label NVARCHAR(255);
UPDATE ##CPRD_final
SET region_label = NULL;

UPDATE f
SET f.region_label = COALESCE(r.Description, 'Unknown')
FROM ##CPRD_final f
LEFT JOIN [CPRD_Lookups_Blotted].[dbo].[Region] r
    ON r.regionid = FLOOR(f.region);

--------------------------------------------------------------------------------
-- 9) Ethnicity (matches your chapter approach):
--    - CPRD: most recent ethnicity record (##CPRD_ethnicity)
--    - HES: most common ethnicity; ties resolved randomly (##HES_ethnicity)
--------------------------------------------------------------------------------

/****** Script for SelectTopNRows command from SSMS  ******/
SELECT a.MedCodeId, patid, Eth19_2021
  FROM [CPRD_Lookups_Blotted].[dbo].[Ethnicity]a
  join [CPRD_Blotted].[dbo].[vw_Observation] b on b.MedCodeId = a.medcodeid
  Where patid in (Select patid from ##kc_all_men) 
order by 1 

SELECT top 2 * from ##kc_all_men

SELECT  c.patid as patid, a.Eth19_2021 as ethnicity, obsdate, yob, kc_start_date, kc_end_date, overall_ddate, cprd_lcd, cprd_end_date
into ##cprd_eth
FROM ##kc_all_men c
JOIN [CPRD_Blotted].[dbo].[Observation] b ON c.patid = b.patid
JOIN [CPRD_Lookups_Blotted].[dbo].[Ethnicity] a ON b.MedCodeId = a.medcodeid 
where   b.medcodeid not in 
('253627011'
,'253628018'
,'253635014'
,'286003011'
,'286005016'
,'456651012'
,'456652017'
,'141291000000111'
,'141421000000114'
,'196691000006118'
,'196731000006114'
,'308131000000114' 
,'649261000006110' 
,'2484471000000115' 
,'2484511000000112'
,'2484551000000111'
,'2484591000000115'
,'4740421000006111'
,'6260901000006118' 
,'6270381000006117'
,'6270391000006119'
,'6364801000006112'
,'6591901000006115'
,'6591911000006117'
,'12009371000006110')

DELETE from ##cprd_eth
where (year(obsdate) < yob)

DELETE from ##cprd_eth
where obsdate IS NULL

DELETE from ##cprd_eth
where (obsdate > cprd_lcd ) or (obsdate > cprd_end_date) or (obsdate > overall_ddate)

SELECT distinct a.patid, b.ethnicity
into ##CPRD_ethnicity
FROM (
    SELECT 
        patid, 
        MAX(obsdate) AS latest_obsdate
    FROM ##cprd_eth
    GROUP BY patid
) a
JOIN ##cprd_eth b ON a.patid = b.patid AND a.latest_obsdate = b.obsdate

drop table ##cprd_eth

drop table ##HES_ethnicity
SELECT patid, ethnicity
INTO ##HES_ethnicity
FROM (
    SELECT patid, ethnicity, ROW_NUMBER() OVER (PARTITION BY patid ORDER BY NEWID()) AS rn
    FROM (
        SELECT a.patid, b1.gen_ethnicity AS ethnicity
        FROM ##kc_all_men a
        JOIN [CPRD_Blotted].[dbo].[e_aurum_hes_patient_22_001798_dm_em] b1 ON a.patid = b1.e_patid
        WHERE b1.gen_ethnicity IS NOT NULL AND b1.gen_ethnicity <> 'Unknown'

        UNION ALL

        SELECT a.patid, b2.gen_ethnicity AS ethnicity
        FROM ##kc_all_men a
        JOIN [CPRD_Blotted].[dbo].[e_aurum_hesae_patient_22_001798_dm] b2 ON a.patid = b2.e_patid
        WHERE b2.gen_ethnicity IS NOT NULL AND b2.gen_ethnicity <> 'Unknown'

        UNION ALL

        SELECT a.patid, b3.gen_ethnicity AS ethnicity
        FROM ##kc_all_men a
        JOIN [CPRD_Blotted].[dbo].[e_aurum_hesop_patient_22_001798_dm_em] b3 ON a.patid = b3.e_patid
        WHERE b3.gen_ethnicity IS NOT NULL AND b3.gen_ethnicity <> 'Unknown'
    ) AS CombinedEthnicity
) AS RandomizedEthnicity
WHERE rn = 1;

WITH CombinedEthnicity AS (
    SELECT 
        a.patid, 
        b1.gen_ethnicity AS ethnicity
    FROM ##kc_all_men a
    JOIN [CPRD_Blotted].[dbo].[e_aurum_hes_patient_22_001798_dm_em] b1 ON a.patid = b1.e_patid
    WHERE b1.gen_ethnicity IS NOT NULL AND b1.gen_ethnicity <> 'Unknown'

    UNION ALL

    SELECT 
        a.patid, 
        b2.gen_ethnicity AS ethnicity
    FROM ##kc_all_men a
    JOIN [CPRD_Blotted].[dbo].[e_aurum_hesae_patient_22_001798_dm] b2 ON a.patid = b2.e_patid
    WHERE b2.gen_ethnicity IS NOT NULL AND b2.gen_ethnicity <> 'Unknown'

    UNION ALL

    SELECT 
        a.patid, 
        b3.gen_ethnicity AS ethnicity
    FROM ##kc_all_men a
    JOIN [CPRD_Blotted].[dbo].[e_aurum_hesop_patient_22_001798_dm_em] b3 ON a.patid = b3.e_patid
    WHERE b3.gen_ethnicity IS NOT NULL AND b3.gen_ethnicity <> 'Unknown'
),

EthnicityCounts AS (
    SELECT
        patid,
        ethnicity,
        COUNT(*) AS count
    FROM CombinedEthnicity
    GROUP BY patid, ethnicity
),

MaxEthnicityCounts AS (
    SELECT
        patid,
        MAX(count) AS max_count
    FROM EthnicityCounts
    GROUP BY patid
),

MostCommonEthnicity AS (
    SELECT
        ec.patid,
        ec.ethnicity,
        ec.count,
        ROW_NUMBER() OVER (PARTITION BY ec.patid ORDER BY ec.count DESC, NEWID()) AS rn
    FROM EthnicityCounts ec
    JOIN MaxEthnicityCounts mec
    ON ec.patid = mec.patid AND ec.count = mec.max_count
)

SELECT 
    patid, 
    ethnicity
INTO ##HES_ethnicity
FROM MostCommonEthnicity
WHERE rn = 1;

--------------------------------------------------------------------------------
-- 10) Symptoms pipeline (depends on ##psa_tests_updated / updated variants)
--------------------------------------------------------------------------------

-- symptoms 
SELECT  a.patid, 
a.yob, a.pracid, a.psa_date, a.age_range_psa, a.kc_birthday, b.obsdate as obsdate, c.CleansedReadCode, c.Term, c.SnomedCTConceptId
      ,c.SnomedCTDescriptionId, datediff(day, obsdate, psa_date) as dayss
into kc_psa.psa_symptoms1
from ##psa_tests_updated a 
join [CPRD_Blotted].[dbo].[Observation] b on a.patid = b.patid
join [CPRD_Lookups_Blotted].[dbo].[EMISMedicalDictionary] c on b.medcodeid = c.medcodeid

where (DATEDIFF(day, obsdate, psa_date) BETWEEN 0 AND 90 )
and (obsdate between '1999-01-01' and '2020-12-31') 

ALTER TABLE kc_psa.psa_symptoms1
ADD symptom VARCHAR(255);

UPDATE kc_psa.psa_symptoms1
SET symptom = CASE
    WHEN SnomedCTConceptID IN
    ( /* long list */ ) THEN 'Back pain'
    WHEN SnomedCTConceptID IN
    ( /* long list */ ) THEN 'Bone pain'
    WHEN SnomedCTConceptID IN
    ( /* long list */ ) THEN 'Erectile dysfunction'
    WHEN SnomedCTConceptID IN
    ( /* long list */ ) THEN 'fatigue'
    WHEN SnomedCTConceptID IN
    ( /* long list */ ) THEN 'Lower urinary tract symptoms'
    WHEN SnomedCTConceptID IN
    ( /* long list */ ) THEN 'nocturia'
    WHEN SnomedCTConceptID IN
    ( /* long list */ ) THEN 'Other urinary tract symptoms'
    WHEN SnomedCTConceptID IN
    ( /* long list */ ) THEN 'Urinary frequency'
    WHEN SnomedCTConceptID IN
    ( /* long list */ ) THEN 'Urinary urgency'
    WHEN SnomedCTConceptID IN
    ( /* long list */ ) THEN 'UTI'
ELSE Term  
END 

drop table ##test_sym
SELECT  distinct a.patid, psa_date, obsdate as symptom_date, symptom_group
into ##test_sym
from ##kc_all_men a 
full join kc_psa.psa_symptoms1 b on a.patid = b.patid
join CPRD_Blotted.dbo.kc_lookup c on c.SnomedCTConceptID = b.SnomedCTConceptId 

SELECT a.patid, a.yob, a.psa_date, a.value, a.kc_birthday, a.age_psa1, a.above_ref_thresh, c.symptom_date, c.symptom_group
into ##final_sym
FROM ##psa_tests_updated1 a
LEFT JOIN ##test_sym c ON a.patid = c.patid AND (c.symptom_date IS NULL OR DATEDIFF(day, c.symptom_date, a.psa_date) BETWEEN 0 AND 90)

SELECT * from ##final_sym 

WITH RankedSymptoms AS (
    SELECT
        patid, yob, pracid, age_psa1, above_ref_thresh, value, 
        psa_date,
        obsdate,
        term,
        dayss, symptom,
        ROW_NUMBER() OVER (
            PARTITION BY patid, obsdate, term
            ORDER BY dayss
        ) AS rank
    FROM
        [CPRD_Blotted].[kc_psa].[psa_symptoms2]
)
SELECT
    patid, yob, pracid, age_psa1, above_ref_thresh, value, 
        psa_date,
        obsdate,
        term,
        dayss, symptom
	into ##kc_symptoms3
FROM
    RankedSymptoms
WHERE
    rank = 1
ORDER BY
    patid,
    obsdate,
    term;

drop table ##kc_symptoms3

SELECT * from ##kc_symptoms4 
where patid = '13950568'

WITH RankedSymptoms AS (
    SELECT
        patid, yob, pracid, age_psa1, above_ref_thresh, value, 
        psa_date, obsdate, term, dayss, symptom,
        ROW_NUMBER() OVER (
            PARTITION BY patid, psa_date
            ORDER BY ABS(DATEDIFF(day, obsdate, psa_date)) ASC
        ) AS rank
    FROM
        [CPRD_Blotted].[kc_psa].[psa_symptoms2]
    WHERE
        DATEDIFF(day, obsdate, psa_date) BETWEEN 0 AND 90
)
SELECT
    patid, yob, pracid, age_psa1, above_ref_thresh, value, 
    psa_date, obsdate, term, dayss, symptom
INTO ##kc_symptoms4
FROM
    RankedSymptoms
WHERE
    rank = 1
ORDER BY
    patid, psa_date, term;

SELECT * From   [CPRD_Blotted].[kc_psa].[psa_symptoms2]
order by 1
