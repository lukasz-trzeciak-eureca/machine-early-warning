# Months of sensor readings, one day to start with

Condition monitoring and anomaly detection without failure examples.

A machine records months of sensor readings. My program names the day to look at first. It compares the readings with the weeks in which the machine was healthy, and it finds the day on which the most signals changed at once. It receives no example of a failure.

**Full article and results: https://eurecaintelligent.dev/article**

**A water pump that kept failing: https://eurecaintelligent.dev/water-pump**

## What was behind the named day

I checked that day on public records of heating substations, wind turbines, metro train compressors and a water pump.

- Heating substations of the German company enercity (https://zenodo.org/records/19496480), winter by winter, each compared with the others. The data come with a list of the faults that customers reported. The program did not receive it, and the days were written down before they were compared with it. There were 50 winters of single substations in which a customer reported a fault. In 21 of them the report came between one day before and seven days after the named day. When the list is moved by other numbers of days, it is about three on average and never more than seven; with the lists of the other substations it is about six. Fourteen of the 21 reports came only after the named day.
- One of these substations day by day: on January 8 the flow was 2,156 litres per hour, on January 9, the named day, it fell to 808. On January 13 the customer reported that there was no heat. A blocked pump was replaced. (The authors have shifted the dates of this record by a number of years that they do not disclose.)
- Another substation, in another winter: from January 8, the named day, there was no heat for three days, and the list has no entry about it. A year later the same happened on January 7, and the program named that day as well.
- 21 wind turbines of a farm in Scotland (https://zenodo.org/records/20204946). On 13 of them the turbine stood still for at least an hour in total on the named day; by chance it would be about two.
- Ten wind turbines of a farm in Greece. They come with a log of their own controllers (the sheets WT01_logs to WT10_logs in the same file). The program did not receive it, and I compared the two only after the days had been written down. On nine of the ten turbines the log holds an alarm on the named day. When the log is moved by 1 to 150 days, it is about one on average and never more than five.
- Behind four of those nine days there was a technical fault, for example a failed pressure tank in the control of a blade, and on the others a strong wind had stopped the turbine for a time. On the tenth turbine I do not know what happened.
- MetroPT, February 11, 2022. In the evening the compressor began to work without a break, and it did not stop for about six hours. The train operator's list of failures does not mention it.
- MetroPT-3, May 13, 2020. The compressor worked without a break for about eleven hours. The list does not mention this day either.
- MetroPT2, June 4, 2022. The readings of that day had been copied into the file from another compressor.
- The pump sensor data on Kaggle, May 7, 2018. The program reported a change on 16 signals at once. In the raw readings, a group of about twenty sensors stayed at less than a third of its usual level from May 7 to May 15, and the status column says normal work all that time.

For comparison: a simple textbook rule on daily averages named such a day on eight of the ten Greek turbines, on 18 of the 21 Scottish ones, and in eight or twelve of the 50 winters of the heating substations, depending on how the rule is written, where the program did it in 21. With two healthy weeks instead of four it was nine of 57 for the rule and 17 for the program, and with the healthy weeks taken a month later 13 of 39 for the rule and 15 for the program. The windiest day of each Greek turbine had an alarm in the log on all ten.

## An alarm for the whole machine

A newer version of the program is meant for continuous work. On two of the compressors its alarm was quiet for months:

- MetroPT2: in three months it sounded in only two stretches. Both had been copied into the file from another compressor. Without them it did not sound once.
- MetroPT: it sounded three times in almost four months, each time during a run without a break longer than half an hour. There were no other runs that long.

I set this alarm on compressors, and it does not fit every machine. On the water pump it came about every second day. On the 95 wind turbine records called CARE to Compare it sounded on about 30 percent of the records that end in a fault and on about 30 percent of the healthy ones. So on a new kind of machine I begin with the report that names one day.

## Where its work ends

- The program shows that a machine has changed, and since when. It does not foretell a failure.
- It does not warn of a fault that comes suddenly, and it does not point to the part that has to be replaced.
- On bearings, batteries and oil wells, simple measures did as well as the formula or better.
- The program has not yet worked at any plant. I am looking for the first one.

## If you use these data

- MetroPT2, June 4, 2022, from 08:19 to 16:22: these are the readings of MetroPT from February 28, 2022, 19:42, to March 1, 2022, 07:49.
- MetroPT2, from July 11, 2022, 08:10 to July 14, 2022, 12:22: these are the readings of MetroPT from May 30 to June 2, 2022.
- MetroPT-3, from February 1 to February 28, 2020: these are the readings of the MetroPT2 compressor from July 2022. In that copy, July 11 to July 14 are its real readings. The oil points to the true date: its six warmest days are the six hottest days in Porto between July 1 and July 28, 2022 (July 7 to 9 and July 12 to 14; weather: https://open-meteo.com/).
- MetroPT, February 11 to 12, 2022: the compressor runs without a break for about six hours. The list of failures does not mention it.
- MetroPT-3, May 13 to 14, 2020: the compressor runs without a break for about eleven hours. The list does not mention it. Another project describes the same run: https://github.com/bkuriakose-labs/industrial-ai-platform
- The file of MetroPT-3 repeats the same readings for hours in several places, 170 hours in total. That project and https://github.com/marcospaula/MetroPT_Reliability_Agent describe them.
- The wind farm in Greece (https://zenodo.org/records/14546480): the data of turbine WT01 on March 27, 2020, and of turbine WT02 from May 5 to May 6, 2020, hold zeros in the temperatures, the speeds and the wind. The log sheets of the same file show what was going on: a failed pressure tank in the control of a blade on WT01 (pitch accumulator), and WT02 stopped twice by alarms on May 5. In the same rows the power column holds about 2,100 kW on average for WT02, although the log has the turbine in an emergency stop until the evening of May 6, so that column adds up to about 37 MWh that WT02 did not produce, and to about 5.5 MWh on WT01. The energy counters of both turbines show no production in the same rows.
- PreDist (https://zenodo.org/records/19496480), substation 5 of manufacturer 2: no heat from January 8 to 10, and in the next winter from January 7 to 9. The list of disturbances has no entry for these days.
- Pump sensor data (https://www.kaggle.com/datasets/nphantawee/pump-sensor-data), May 1 to May 4 and May 7 to May 15, 2018: a large part of the sensors is at less than a third of its usual level, and the status column says normal work.

A quick check of MetroPT2 needs only that file. The time and the GPS columns were not copied, only the sensor readings. So on June 4 the file (https://zenodo.org/records/7766691) shows the train moving, for more than half an hour in total, with almost no air pressure (TP3 below 1 bar). On all the other days, outside the two copied stretches, the pressure never fell below 7 bar while the train was moving.

Four researchers describe the same copies in a preprint of December 9, 2026. I found it after my own comparison: https://www.preprints.org/manuscript/202612.0957 They take February 2020 as the original and July 2022 as the copy; the weather points the other way.

## A blind test

If you are responsible for machines that record sensor readings, I offer a blind test. You give me the record of one machine and the weeks in which it was healthy. You do not tell me what happened to it later. I give you back one day to start with, a list of the other days and, for each sensor that changed, what it usually showed and how far it went. You compare them with your own log. What to prepare: https://eurecaintelligent.dev/machine-owners

Write to me at lukashtrzeciak@gmail.com.

## About this repository

There is no code here. I do not describe how the formula is built, because the method is the subject of patent applications filed with the United States Patent and Trademark Office.

All rights to the formula and the program belong to me alone; there is no company and there are no partners.

Lukasz Trzeciak, https://eurecaintelligent.dev, https://www.linkedin.com/in/lukasz-trzeciak-eureca/
