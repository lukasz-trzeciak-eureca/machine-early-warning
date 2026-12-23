# Early warning of machine faults from sensor readings

I am building a program that reads data from the sensors of a machine and establishes whether the machine still works the way it did when it was healthy. It receives a healthy period of the same machine, and no example of a failure.

**Full article and results: https://eurecaintelligent.dev/article**

## What repeated on public data

In four public records the program's alarms point to something that the description of the record does not say:

- MetroPT2, a metro train compressor in Porto: it announced a change of the whole machine in only two stretches. Both had been copied into the file from another compressor. Without them, that alarm did not come once in three months.
- MetroPT, a second compressor: three such alarms in almost four months, each during a run without a break longer than half an hour. One of these runs lasted about six hours, and the train operator's list of failures does not mention it.
- MetroPT-3, a third compressor: when I took the healthy period from the first month, it reported a change right after that month. The month belongs to another machine.
- The pump sensor data on Kaggle: for May 7, 2018, it reported a change on 16 signals at once. In the raw readings, a group of about twenty sensors stayed at less than a third of its usual level from May 7 to May 15, and the status column says normal work all that time. This result comes from a simpler version of the program, which reads a file and writes a report.

The newer version of the program, with the same settings, read all these records and the records of ten wind turbines.

## Limits

- The program shows that a machine has changed. It does not foretell a failure. On compressors, on the water pump and on wind turbines I could not show that alarms come before failures more often than by chance. On the 95 records called CARE to Compare, the whole-machine alarm sounded on about 30 percent of the records that end in a fault and on about 30 percent of the healthy ones.
- It still speaks too often. On the water pump the whole-machine alarm came about every second day, even with a new healthy period after each repair. On the compressors, messages about single sensors came on more than half of the days.
- It does not warn of a fault that comes suddenly, and it does not point to the part that has to be replaced.
- On bearings, batteries and oil wells, simple measures did as well as the formula or better.
- The program has not yet worked at any plant.

## Corrections, December 2026

I withdraw these claims from earlier versions of this description:

- An alarm seven and a half days before an air leak, and 24 of 27 alarms close to failures. The failures in that file belong to the other compressor.
- 56 percent fewer false alarms on oil wells. That difference came from the way the thresholds had been set, and not from the formula.

## If you use these data

- MetroPT2, June 4, 2022, from 08:19 to 16:22: these are the readings of MetroPT from February 28, 2022, 19:42, to March 1, 2022, 07:49.
- MetroPT2, from July 11, 2022, 08:10 to July 14, 2022, 12:22: these are the readings of MetroPT from May 30 to June 2, 2022.
- MetroPT-3, from February 1 to February 28, 2020: these are the readings of the MetroPT2 compressor from July 2022. In that copy, July 11 to July 14 are its real readings.
- Pump sensor data (https://www.kaggle.com/datasets/nphantawee/pump-sensor-data), May 1 to May 4 and May 7 to May 15, 2018: a large part of the sensors is at less than a third of its usual level, and the status column says normal work.

A quick check of MetroPT2 needs only that file. The time and the GPS columns were not copied, only the sensor readings. So on June 4 the file (https://zenodo.org/records/7766691) shows the train moving, for more than half an hour in total, with almost no air pressure (TP3 below 1 bar). On all the other days, outside the two copied stretches, the pressure never fell below 7 bar while the train was moving.

Four researchers describe the same copies in a preprint of December 9, 2026. I found it after my own comparison: https://www.preprints.org/manuscript/202612.0957

## A blind test

If you are responsible for machines that record sensor readings, I offer a blind test. You give me the record of one machine and the weeks in which it was healthy. You do not tell me what happened to it later. I give you back the days and the sensors that changed, and you compare them with your own log. What to prepare: https://eurecaintelligent.dev/machine-owners

Write to me at lukashtrzeciak@gmail.com.

## About this repository

There is no code here. I do not describe how the formula is built, because the method is the subject of patent applications filed with the United States Patent and Trademark Office.

All rights to the formula and the program belong to me alone; there is no company and there are no partners.

Lukasz Trzeciak, https://eurecaintelligent.dev, https://www.linkedin.com/in/lukasz-trzeciak-eureca/
