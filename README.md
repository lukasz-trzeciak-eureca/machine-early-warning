# Early warning for machines, from the sensors they already have

An inexpensive filter for smaller firms and a second pair of eyes for large ones: without an AI it says which machine no longer works as before, and since when.

What you give and what you get is on the page with my services: https://eurecaintelligent.dev/possibilities

Condition monitoring and anomaly detection without failure examples.

An ordinary alarm sounds when a reading crosses a limit. By then it may be too late. Early warning asks a different question: does this machine still work the way it did before? A machine can stay within all its limits and already work differently. The time between that change and a failure is the time to act.

Early fault detection begins with this question. I have a formula and a program that ask it. They use only the readings that a machine already records. The same program, without a single changed setting, went through public sensor data from heating substations, metro compressors, a water pump, wind turbines, bearings, batteries and oil wells. Nobody set an alarm limit for any of the sensors. A few weeks of readings are enough. Then I put changes into copies of the readings, told the program nothing, and counted what it found.

- A change that stays: I put 11,908 into copies of the readings, and the program found 11,908.
- A change that grows evenly for a week: I put in 11,072, and the program found 11,072 while they were still growing.
- One senseless reading among ordinary ones: I put in 6,417, and 6,400 of them caused no alarm.
- A sensor that stopped: I stopped one in 392 machine records, and the program named it in 392. A machine record is one machine in one record, for example one building in one winter.
- The same readings in other units: the same answer in 538 of 538 machine records.
- The same readings arriving in portions, as they do in daily work: the same answer in 538 of 538, and no messages taken back.

| Kind of equipment | Machine records | Lasting changes found | One senseless reading caused no alarm | Stopped sensor named | Sensors |
|---|---|---|---|---|---|
| Heating substations | 349 | 6,314 of 6,314 | 3,163 of 3,174 | 336 of 336 | 3,178 |
| Wind turbines | 31 | 4,150 of 4,150 | 2,074 of 2,075 | 31 of 31 | 2,075 |
| Metro compressors | 3 | 46 of 46 | 23 of 23 | 3 of 3 | 23 |
| Water pump | 1 | 102 of 102 | 51 of 51 | 1 of 1 | 51 |
| Bearings | 3 | 62 of 62 | 32 of 32 | 3 of 3 | 32 |
| Batteries | 137 | 1,068 of 1,068 | 947 of 952 | 4 of 4 | 959 |
| Oil wells | 14 | 166 of 166 | 110 of 110 | 14 of 14 | 110 |
| All | 538 | 11,908 of 11,908 | 6,400 of 6,417 | 392 of 392 | 6,428 |

How the trials were made. I worked on copies of the readings and changed one sensor at a time: for a few days it showed clearly more than usual, and in a separate trial clearly less. Then I did the same with the next sensor. After that I put one completely senseless value among ordinary readings, and the program was supposed to stay silent. On every machine that was still sending readings and had a suitable sensor, I let one such sensor repeat the same number for days, and I looked whether the page names it. I converted every quantity into another unit. And I gave the program the same record in portions. Sensors and machines on which such a change could not be put in or could not be told apart were left out.

A fault can also creep in slowly. So I repeated the first trials with a change that starts from nothing and grows evenly for a week. On every kind of equipment, every one of these changes was noticed before it stopped growing. Then I repeated the first trials with a sudden change of half the size, and on every kind of equipment the program noticed more than 95 of every 100. Fewer sensors took part in the trials with a growing change; on batteries most of them were left out.

One line of these results is one kind of equipment, a machine record is one machine in one record, and a sensor is one column of readings. From the file of the wind farm in Greece I first took out the four columns that come from the turbines' own alarm log, so that the program could not see the alarms. The same building counts again for another winter or for other learning weeks: the 349 records of heating substations come from 87 buildings. Some records are shorter than weeks of work: those of the batteries, of the oil wells and most of the bearing experiments. I stretched their time. In the program itself nothing was set for any of them except the dates of the learning weeks.

**The article with all the results: https://eurecaintelligent.dev/article**

**How the work is checked, the second article: https://eurecaintelligent.dev/how-i-set-up-claude**

**Readings in public files that are not the machine's own, and how I know: https://eurecaintelligent.dev/how-i-know**

**Services, and for whom each of them is: https://eurecaintelligent.dev/possibilities**

**For machine owners: https://eurecaintelligent.dev/machine-owners**

**For heating companies: https://eurecaintelligent.dev/heating-companies (in German: https://eurecaintelligent.dev/fernwaerme)**

**A water pump that kept failing: https://eurecaintelligent.dev/water-pump**

## What it found in real records

These changes I put in myself. Real faults are harder, and some public data sets make it possible to check those too. At the heating substations of one manufacturer customers reported 35 faults, and in 12 of these cases the program would have shown the building from one to seven days before the call, if the readings had reached it during the day. Pointing at random would have given about five. If the readings came only once a night, the building would still have been on the morning page when the customer called, though in seven of the 12 cases only since that same morning.

**The wrong meter for 501 days.** In public data from a German heating company the system stored the readings of another meter for more than sixteen months: 1,598 megawatt-hours instead of the 7,385 that the right one had counted. Neither meter looked broken: the heat of each agreed with its own flow and temperatures. The program named the day on which this began, though not the reason.

**Electricity that never was.** In the public file of a wind turbine in Greece the power column shows about two megawatts for almost eighteen hours in which the turbine stood in an emergency stop: about 37 megawatt-hours that it never produced. It is the day that the report puts first for this turbine.

**One message in two months.** About a metro compressor in Porto the program wrote only once after the learning weeks, on June 4. On the operator's list it is a failure. The program did not say why. About eight hours of June 4 stand in the files of both metro compressors, so the program, which wrote about that day and no other, was right in the most literal way: it was not the same machine. A second stretch of this kind, in July, moved some of the same sensors, but the program did not write about it. With both stretches taken out, it wrote nothing at all.

**A pump that kept failing.** After the learning weeks the pump failed five times, and all five days are among the first seven in the report. The report also led me to more than eight days in May on which about twenty sensors had gone quiet, although the file calls them normal work.

## First there was a formula

I derived it, and the use for it I found later.

- Nobody has to set an alarm limit.
- The same readings, the same weeks and the same version of the program always give the same answer.
- It needs no examples of failures.

## If you use these data

The records are public, and these places in them are worth knowing before you draw conclusions.

- MetroPT2, June 4, 2022, from 08:19 to 16:22: these are the readings of MetroPT from February 28, 2022, 19:42, to March 1, 2022, 07:49.
- MetroPT2, from July 11, 2022, 08:10 to July 14, 2022, 12:22: these are the readings of MetroPT from May 30 to June 2, 2022.
- Both stretches are the two failures on the operator's list for MetroPT2, each with two hours added before and after.
- MetroPT-3, from February 1 to February 28, 2020: these are the readings of the MetroPT2 compressor from July 2022. In that copy, the days July 11 to July 14 do not match.
- MetroPT, February 11 to 12, 2022: the compressor runs without a break for about six hours. The operator's list of failures does not mention it.
- The file of MetroPT-3 repeats the same readings for hours in several places. That project and https://github.com/marcospaula/MetroPT_Reliability_Agent describe them.
- The wind farm in Greece: the data of turbine WT01 on March 27, 2020, and of turbine WT02 from May 5 to May 6, 2020, hold zeros in the temperatures, the speeds and the wind, while the power column goes on showing production. The energy counters of both turbines show none in the same rows.
- PreDist, substation 5 of manufacturer 2: no heat from January 8 to 10, and in the next winter from January 7 to 9. The list of disturbances has no entry for these days.
- The water pump, May 1 to May 4 and May 7 to May 15, 2018: a large part of the sensors is at less than a third of its usual level, and the status column says normal work.

A quick check of MetroPT2 needs only that file. The time, the GPS columns and one of the pressures (Reservoirs) differ between the two files, and in the July stretch another pressure (DV_pressure) differs as well. So on June 4 the file shows the train moving, for more than half an hour in total, with almost no air pressure.

Four researchers describe the same copies in a preprint of December 9, 2026: https://www.preprints.org/manuscript/202612.0957

## Where it ends

- When something breaks and the readings did not change beforehand, the program cannot warn of it.
- At the heating substations of one manufacturer it did not announce 23 of the 35 reported faults.
- On wind turbines it shows a standstill and does not warn of it.
- Where somebody already has a good rule for one kind of signal, the program does not replace it. It is meant for all the other sensors, for which nobody has such a rule.
- I chose the learning weeks myself: early in the record, in the heating season, or soon after a failure. Nobody who knows these machines has confirmed them. A result with weeks that the owner pointed to does not exist yet.
- The program has not yet worked at any plant.

## Choose a record and check me

Or choose a record for me, a public one or one of your own machines, and tell me only which weeks were ordinary. I give back the page and the test, and you compare them with what you know.

## What is ready to be taken over

- The formula and the method of using it, with patent applications filed with the United States Patent and Trademark Office.
- The program, which takes the files a company already has, in Excel, CSV or ZIP.
- Two reports, each with a finished example: about a single machine (https://eurecaintelligent.dev/sample-report.pdf) and about many heating substations (https://eurecaintelligent.dev/sample-report-heating.pdf).
- All the measurements on public data, the weak ones too, so that each of them can be repeated.

## About this repository

There is no code here. I do not send the program to anyone. One copy would be enough, and all my work would be out for free. It can work on a closed server, where the readings come in and the pages go out, until somebody decides to take it over. I do not describe how it is built, because the formula, together with the method of using it, is the subject of patent applications filed with the United States Patent and Trademark Office.

All rights to the formula and the program belong to me alone; there is no company and there are no partners.

## Data

- Heating substations, Germany: https://zenodo.org/records/19496480
- Wind turbines, Greece: https://zenodo.org/records/14546480
- Wind turbines, Hill of Towie, Scotland: https://zenodo.org/records/20204946
- Metro compressors, Porto: https://zenodo.org/records/7766691 https://zenodo.org/records/6854240 https://archive.ics.uci.edu/dataset/791/metropt+3+dataset
- Water pump: https://www.kaggle.com/datasets/nphantawee/pump-sensor-data
- Bearings: https://data.nasa.gov/dataset/ims-bearings
- Batteries: https://data.matr.io/1/
- Oil wells: https://github.com/petrobras/3W

Lukasz Trzeciak, https://eurecaintelligent.dev, https://www.linkedin.com/in/lukasz-trzeciak-eureca/, lukashtrzeciak@gmail.com