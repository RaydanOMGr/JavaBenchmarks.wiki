The [ArrayCopyBenchmark](https://github.com/RaydanOMGr/JavaBenchmarks/blob/master/src/jmh/java/me/andreasmelone/benchmarks/ArrayCopyBenchmark.java) tests whether `Arrays.copyOf` and a raw `System.arraycopy` show any difference in performance

<img width="1000" height="120" alt="image" src="https://github.com/user-attachments/assets/c31da549-1706-430c-bf19-e940f2c3c8c1" /><br>
<sup><sub>Visualized using https://jmh.morethan.io/</sub></sup>

As you can see, there is virtually no difference in throughput between a direct `System.arraycopy` invocation and an `Arrays.copyOf` invocation

The GC pressure is also essentially the same for both, so it's safe to use `Arrays.copyOf`

| Measurement | `Arrays.copyOf`            | `System.arraycopy`         |
| ----------- | -------------------------- | -------------------------- |
| Throughput  | 1082807.23 ± 5331.65 ops/s | 1078264.46 ± 6314.83 ops/s |
| GC Alloc    | 17871.92 ± 85.82 MB/s      | 17795.05 ± 100.2 MB/s

---

## JSON
```json
[
	{
		"jmhVersion": "1.36",
		"benchmark": "me.andreasmelone.benchmarks.ArrayCopyBenchmark.arrayCopy",
		"mode": "thrpt",
		"threads": 2,
		"forks": 3,
		"jvm": "/usr/lib/jvm/java-21-openjdk/bin/java",
		"jvmArgs": [
			"-Xms2G",
			"-Xmx2G",
			"-XX:+UseG1GC",
			"-XX:+AlwaysPreTouch"
		],
		"jdkVersion": "21.0.13.0.3",
		"vmName": "OpenJDK 64-Bit Server VM",
		"vmVersion": "21.0.13.0.3+1-alpine-r0",
		"warmupIterations": 3,
		"warmupTime": "5 s",
		"warmupBatchSize": 1,
		"measurementIterations": 5,
		"measurementTime": "5 s",
		"measurementBatchSize": 1,
		"primaryMetric": {
			"score": 1082807.2319763817,
			"scoreError": 5331.659966154591,
			"scoreConfidence": [
				1077475.5720102272,
				1088138.8919425362
			],
			"scorePercentiles": {
				"0.0": 1073511.9032711624,
				"50.0": 1082714.2434312934,
				"90.0": 1089119.19384586,
				"95.0": 1089233.1816555415,
				"99.0": 1089233.1816555415,
				"99.9": 1089233.1816555415,
				"99.99": 1089233.1816555415,
				"99.999": 1089233.1816555415,
				"99.9999": 1089233.1816555415,
				"100.0": 1089233.1816555415
			},
			"scoreUnit": "ops/s",
			"rawData": [
				[
					1089043.2019727388,
					1088257.8149785744,
					1073511.9032711624,
					1088891.7536775717,
					1089233.1816555415
				],
				[
					1083368.1764627518,
					1080164.482675937,
					1082714.2434312934,
					1084410.2438606266,
					1078775.4449628976
				],
				[
					1087483.9327759217,
					1080625.759935,
					1078023.89667681,
					1080696.7946917166,
					1076907.6486171833
				]
			]
		},
		"secondaryMetrics": {
			"·asm": {
				"score": "NaN",
				"scoreError": "NaN",
				"scoreConfidence": [
					"NaN",
					"NaN"
				],
				"scorePercentiles": {
					"0.0": "NaN",
					"50.0": "NaN",
					"90.0": "NaN",
					"95.0": "NaN",
					"99.0": "NaN",
					"99.9": "NaN",
					"99.99": "NaN",
					"99.999": "NaN",
					"99.9999": "NaN",
					"100.0": "NaN"
				},
				"scoreUnit": "---",
				"rawData": [
					[],
					[],
					[]
				]
			},
			"·class.load": {
				"score": 0,
				"scoreError": 0,
				"scoreConfidence": [
					0,
					0
				],
				"scorePercentiles": {
					"0.0": 0,
					"50.0": 0,
					"90.0": 0,
					"95.0": 0,
					"99.0": 0,
					"99.9": 0,
					"99.99": 0,
					"99.999": 0,
					"99.9999": 0,
					"100.0": 0
				},
				"scoreUnit": "classes/sec",
				"rawData": [
					[
						0,
						0,
						0,
						0,
						0
					],
					[
						0,
						0,
						0,
						0,
						0
					],
					[
						0,
						0,
						0,
						0,
						0
					]
				]
			},
			"·class.load.norm": {
				"score": 0,
				"scoreError": 0,
				"scoreConfidence": [
					0,
					0
				],
				"scorePercentiles": {
					"0.0": 0,
					"50.0": 0,
					"90.0": 0,
					"95.0": 0,
					"99.0": 0,
					"99.9": 0,
					"99.99": 0,
					"99.999": 0,
					"99.9999": 0,
					"100.0": 0
				},
				"scoreUnit": "classes/op",
				"rawData": [
					[
						0,
						0,
						0,
						0,
						0
					],
					[
						0,
						0,
						0,
						0,
						0
					],
					[
						0,
						0,
						0,
						0,
						0
					]
				]
			},
			"·class.unload": {
				"score": 0,
				"scoreError": 0,
				"scoreConfidence": [
					0,
					0
				],
				"scorePercentiles": {
					"0.0": 0,
					"50.0": 0,
					"90.0": 0,
					"95.0": 0,
					"99.0": 0,
					"99.9": 0,
					"99.99": 0,
					"99.999": 0,
					"99.9999": 0,
					"100.0": 0
				},
				"scoreUnit": "classes/sec",
				"rawData": [
					[
						0,
						0,
						0,
						0,
						0
					],
					[
						0,
						0,
						0,
						0,
						0
					],
					[
						0,
						0,
						0,
						0,
						0
					]
				]
			},
			"·class.unload.norm": {
				"score": 0,
				"scoreError": 0,
				"scoreConfidence": [
					0,
					0
				],
				"scorePercentiles": {
					"0.0": 0,
					"50.0": 0,
					"90.0": 0,
					"95.0": 0,
					"99.0": 0,
					"99.9": 0,
					"99.99": 0,
					"99.999": 0,
					"99.9999": 0,
					"100.0": 0
				},
				"scoreUnit": "classes/op",
				"rawData": [
					[
						0,
						0,
						0,
						0,
						0
					],
					[
						0,
						0,
						0,
						0,
						0
					],
					[
						0,
						0,
						0,
						0,
						0
					]
				]
			},
			"·gc.alloc.rate": {
				"score": 17871.92367620981,
				"scoreError": 85.82192624154752,
				"scoreConfidence": [
					17786.101749968264,
					17957.74560245136
				],
				"scorePercentiles": {
					"0.0": 17722.08423580886,
					"50.0": 17874.113166041458,
					"90.0": 17970.82792446733,
					"95.0": 17975.87421925679,
					"99.0": 17975.87421925679,
					"99.9": 17975.87421925679,
					"99.99": 17975.87421925679,
					"99.999": 17975.87421925679,
					"99.9999": 17975.87421925679,
					"100.0": 17975.87421925679
				},
				"scoreUnit": "MB/sec",
				"rawData": [
					[
						17964.208306936653,
						17960.93517361729,
						17722.08423580886,
						17975.87421925679,
						17967.46372794102
					],
					[
						17884.65657750893,
						17823.651002602004,
						17874.113166041458,
						17901.75526353557,
						17808.701600108237
					],
					[
						17952.45437009358,
						17828.696087362136,
						17796.555909730854,
						17840.668140460613,
						17777.037362143157
					]
				]
			},
			"·gc.alloc.rate.norm": {
				"score": 17312.00017314812,
				"scoreError": 0.000004793551035182883,
				"scoreConfidence": [
					17312.00016835457,
					17312.00017794167
				],
				"scorePercentiles": {
					"0.0": 17312.00016747875,
					"50.0": 17312.000174095094,
					"90.0": 17312.000179595787,
					"95.0": 17312.000185193556,
					"99.0": 17312.000185193556,
					"99.9": 17312.000185193556,
					"99.99": 17312.000185193556,
					"99.999": 17312.000185193556,
					"99.9999": 17312.000185193556,
					"100.0": 17312.000185193556
				},
				"scoreUnit": "B/op",
				"rawData": [
					[
						17312.00016747875,
						17312.000185193556,
						17312.00017586394,
						17312.00016750314,
						17312.000173323813
					],
					[
						17312.000174263754,
						17312.000174781217,
						17312.000174369365,
						17312.000174095094,
						17312.000168999522
					],
					[
						17312.000173500135,
						17312.00017470692,
						17312.00016919215,
						17312.000168773528,
						17312.000175176912
					]
				]
			},
			"·gc.count": {
				"score": 1104,
				"scoreError": "NaN",
				"scoreConfidence": [
					1104,
					1104
				],
				"scorePercentiles": {
					"0.0": 73,
					"50.0": 74,
					"90.0": 74,
					"95.0": 74,
					"99.0": 74,
					"99.9": 74,
					"99.99": 74,
					"99.999": 74,
					"99.9999": 74,
					"100.0": 74
				},
				"scoreUnit": "counts",
				"rawData": [
					[
						74,
						74,
						73,
						74,
						74
					],
					[
						74,
						73,
						74,
						73,
						74
					],
					[
						74,
						74,
						73,
						73,
						73
					]
				]
			},
			"·gc.time": {
				"score": 1738,
				"scoreError": "NaN",
				"scoreConfidence": [
					1738,
					1738
				],
				"scorePercentiles": {
					"0.0": 112,
					"50.0": 116,
					"90.0": 118,
					"95.0": 118,
					"99.0": 118,
					"99.9": 118,
					"99.99": 118,
					"99.999": 118,
					"99.9999": 118,
					"100.0": 118
				},
				"scoreUnit": "ms",
				"rawData": [
					[
						115,
						117,
						112,
						113,
						118
					],
					[
						118,
						114,
						117,
						116,
						117
					],
					[
						116,
						118,
						116,
						116,
						115
					]
				]
			},
			"·perf": {
				"score": "NaN",
				"scoreError": "NaN",
				"scoreConfidence": [
					"NaN",
					"NaN"
				],
				"scorePercentiles": {
					"0.0": "NaN",
					"50.0": "NaN",
					"90.0": "NaN",
					"95.0": "NaN",
					"99.0": "NaN",
					"99.9": "NaN",
					"99.99": "NaN",
					"99.999": "NaN",
					"99.9999": "NaN",
					"100.0": "NaN"
				},
				"scoreUnit": "---",
				"rawData": [
					[],
					[],
					[]
				]
			}
		}
	},
	{
		"jmhVersion": "1.36",
		"benchmark": "me.andreasmelone.benchmarks.ArrayCopyBenchmark.systemArrayCopy",
		"mode": "thrpt",
		"threads": 2,
		"forks": 3,
		"jvm": "/usr/lib/jvm/java-21-openjdk/bin/java",
		"jvmArgs": [
			"-Xms2G",
			"-Xmx2G",
			"-XX:+UseG1GC",
			"-XX:+AlwaysPreTouch"
		],
		"jdkVersion": "21.0.13.0.3",
		"vmName": "OpenJDK 64-Bit Server VM",
		"vmVersion": "21.0.13.0.3+1-alpine-r0",
		"warmupIterations": 3,
		"warmupTime": "5 s",
		"warmupBatchSize": 1,
		"measurementIterations": 5,
		"measurementTime": "5 s",
		"measurementBatchSize": 1,
		"primaryMetric": {
			"score": 1078264.4608183296,
			"scoreError": 6314.837911230309,
			"scoreConfidence": [
				1071949.6229070993,
				1084579.2987295599
			],
			"scorePercentiles": {
				"0.0": 1063448.1712218844,
				"50.0": 1079387.2373250863,
				"90.0": 1084428.1110255336,
				"95.0": 1085349.492218702,
				"99.0": 1085349.492218702,
				"99.9": 1085349.492218702,
				"99.99": 1085349.492218702,
				"99.999": 1085349.492218702,
				"99.9999": 1085349.492218702,
				"100.0": 1085349.492218702
			},
			"scoreUnit": "ops/s",
			"rawData": [
				[
					1083813.8568967548,
					1079387.2373250863,
					1077586.6611871202,
					1078644.8186112496,
					1083104.5002850806
				],
				[
					1074823.922421841,
					1085349.492218702,
					1070625.9433739958,
					1080370.509317396,
					1083698.3207887663
				],
				[
					1081827.52347753,
					1082322.7287603256,
					1073872.0475328763,
					1063448.1712218844,
					1075091.1788563346
				]
			]
		},
		"secondaryMetrics": {
			"·asm": {
				"score": "NaN",
				"scoreError": "NaN",
				"scoreConfidence": [
					"NaN",
					"NaN"
				],
				"scorePercentiles": {
					"0.0": "NaN",
					"50.0": "NaN",
					"90.0": "NaN",
					"95.0": "NaN",
					"99.0": "NaN",
					"99.9": "NaN",
					"99.99": "NaN",
					"99.999": "NaN",
					"99.9999": "NaN",
					"100.0": "NaN"
				},
				"scoreUnit": "---",
				"rawData": [
					[],
					[],
					[]
				]
			},
			"·class.load": {
				"score": 0,
				"scoreError": 0,
				"scoreConfidence": [
					0,
					0
				],
				"scorePercentiles": {
					"0.0": 0,
					"50.0": 0,
					"90.0": 0,
					"95.0": 0,
					"99.0": 0,
					"99.9": 0,
					"99.99": 0,
					"99.999": 0,
					"99.9999": 0,
					"100.0": 0
				},
				"scoreUnit": "classes/sec",
				"rawData": [
					[
						0,
						0,
						0,
						0,
						0
					],
					[
						0,
						0,
						0,
						0,
						0
					],
					[
						0,
						0,
						0,
						0,
						0
					]
				]
			},
			"·class.load.norm": {
				"score": 0,
				"scoreError": 0,
				"scoreConfidence": [
					0,
					0
				],
				"scorePercentiles": {
					"0.0": 0,
					"50.0": 0,
					"90.0": 0,
					"95.0": 0,
					"99.0": 0,
					"99.9": 0,
					"99.99": 0,
					"99.999": 0,
					"99.9999": 0,
					"100.0": 0
				},
				"scoreUnit": "classes/op",
				"rawData": [
					[
						0,
						0,
						0,
						0,
						0
					],
					[
						0,
						0,
						0,
						0,
						0
					],
					[
						0,
						0,
						0,
						0,
						0
					]
				]
			},
			"·class.unload": {
				"score": 0,
				"scoreError": 0,
				"scoreConfidence": [
					0,
					0
				],
				"scorePercentiles": {
					"0.0": 0,
					"50.0": 0,
					"90.0": 0,
					"95.0": 0,
					"99.0": 0,
					"99.9": 0,
					"99.99": 0,
					"99.999": 0,
					"99.9999": 0,
					"100.0": 0
				},
				"scoreUnit": "classes/sec",
				"rawData": [
					[
						0,
						0,
						0,
						0,
						0
					],
					[
						0,
						0,
						0,
						0,
						0
					],
					[
						0,
						0,
						0,
						0,
						0
					]
				]
			},
			"·class.unload.norm": {
				"score": 0,
				"scoreError": 0,
				"scoreConfidence": [
					0,
					0
				],
				"scorePercentiles": {
					"0.0": 0,
					"50.0": 0,
					"90.0": 0,
					"95.0": 0,
					"99.0": 0,
					"99.9": 0,
					"99.99": 0,
					"99.999": 0,
					"99.9999": 0,
					"100.0": 0
				},
				"scoreUnit": "classes/op",
				"rawData": [
					[
						0,
						0,
						0,
						0,
						0
					],
					[
						0,
						0,
						0,
						0,
						0
					],
					[
						0,
						0,
						0,
						0,
						0
					]
				]
			},
			"·gc.alloc.rate": {
				"score": 17795.05116942259,
				"scoreError": 100.19609237812172,
				"scoreConfidence": [
					17694.855077044467,
					17895.247261800712
				],
				"scorePercentiles": {
					"0.0": 17555.70212833044,
					"50.0": 17809.48529712731,
					"90.0": 17892.771778437243,
					"95.0": 17896.698533177598,
					"99.0": 17896.698533177598,
					"99.9": 17896.698533177598,
					"99.99": 17896.698533177598,
					"99.999": 17896.698533177598,
					"99.9999": 17896.698533177598,
					"100.0": 17896.698533177598
				},
				"scoreUnit": "MB/sec",
				"rawData": [
					[
						17884.63409665229,
						17809.48529712731,
						17789.315448246314,
						17806.45975445263,
						17862.871469170037
					],
					[
						17743.766126183284,
						17896.698533177598,
						17674.22939375029,
						17833.057240045437,
						17890.153941943674
					],
					[
						17851.878780096227,
						17858.367774528855,
						17727.84359918642,
						17555.70212833044,
						17741.303958448094
					]
				]
			},
			"·gc.alloc.rate.norm": {
				"score": 17312.000169927596,
				"scoreError": 0.000005699101666894309,
				"scoreConfidence": [
					17312.000164228495,
					17312.000175626697
				],
				"scorePercentiles": {
					"0.0": 17312.00015792878,
					"50.0": 17312.000169261548,
					"90.0": 17312.000177583694,
					"95.0": 17312.00018067172,
					"99.0": 17312.00018067172,
					"99.9": 17312.00018067172,
					"99.99": 17312.00018067172,
					"99.999": 17312.00018067172,
					"99.9999": 17312.00018067172,
					"100.0": 17312.00018067172
				},
				"scoreUnit": "B/op",
				"rawData": [
					[
						17312.00017419404,
						17312.000168979357,
						17312.000169261548,
						17312.000169093022,
						17312.00016248919
					],
					[
						17312.000169697687,
						17312.000168050843,
						17312.000170361825,
						17312.00018067172,
						17312.000168178212
					],
					[
						17312.00016853942,
						17312.000174433,
						17312.00015792878,
						17312.00017151036,
						17312.00017552501
					]
				]
			},
			"·gc.count": {
				"score": 1098,
				"scoreError": "NaN",
				"scoreConfidence": [
					1098,
					1098
				],
				"scorePercentiles": {
					"0.0": 72,
					"50.0": 73,
					"90.0": 74,
					"95.0": 74,
					"99.0": 74,
					"99.9": 74,
					"99.99": 74,
					"99.999": 74,
					"99.9999": 74,
					"100.0": 74
				},
				"scoreUnit": "counts",
				"rawData": [
					[
						74,
						73,
						73,
						73,
						74
					],
					[
						73,
						73,
						73,
						73,
						74
					],
					[
						74,
						73,
						73,
						72,
						73
					]
				]
			},
			"·gc.time": {
				"score": 1739,
				"scoreError": "NaN",
				"scoreConfidence": [
					1739,
					1739
				],
				"scorePercentiles": {
					"0.0": 114,
					"50.0": 116,
					"90.0": 119.2,
					"95.0": 121,
					"99.0": 121,
					"99.9": 121,
					"99.99": 121,
					"99.999": 121,
					"99.9999": 121,
					"100.0": 121
				},
				"scoreUnit": "ms",
				"rawData": [
					[
						121,
						118,
						115,
						117,
						116
					],
					[
						116,
						114,
						115,
						114,
						116
					],
					[
						118,
						116,
						114,
						115,
						114
					]
				]
			},
			"·perf": {
				"score": "NaN",
				"scoreError": "NaN",
				"scoreConfidence": [
					"NaN",
					"NaN"
				],
				"scorePercentiles": {
					"0.0": "NaN",
					"50.0": "NaN",
					"90.0": "NaN",
					"95.0": "NaN",
					"99.0": "NaN",
					"99.9": "NaN",
					"99.99": "NaN",
					"99.999": "NaN",
					"99.9999": "NaN",
					"100.0": "NaN"
				},
				"scoreUnit": "---",
				"rawData": [
					[],
					[],
					[]
				]
			}
		}
	}
]
```

## Output Log
```java
# JMH version: 1.36
# VM version: JDK 21.0.13.0.3, OpenJDK 64-Bit Server VM, 21.0.13.0.3+1-alpine-r0
# VM invoker: /usr/lib/jvm/java-21-openjdk/bin/java
# VM options: -Xms2G -Xmx2G -XX:+UseG1GC -XX:+AlwaysPreTouch
# Blackhole mode: compiler (auto-detected, use -Djmh.blackhole.autoDetect=false to disable)
# Warmup: 3 iterations, 5 s each
# Measurement: 5 iterations, 5 s each
# Timeout: 10 min per iteration
# Threads: 2 threads, will synchronize iterations
# Benchmark mode: Throughput, ops/time
# Benchmark: me.andreasmelone.benchmarks.ArrayCopyBenchmark.arrayCopy

# Run progress: 0.00% complete, ETA 04:08:00
# Fork: 1 of 3
# Preparing profilers: LinuxPerfProfiler LinuxPerfAsmProfiler 
# Profilers consume stdout and stderr from target VM, use -v EXTRA to copy to console
# Warmup Iteration   1: 1084284.013 ops/s
# Warmup Iteration   2: 1096199.366 ops/s
# Warmup Iteration   3: 1088669.093 ops/s
Iteration   1: 1089043.202 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17964.208 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           74.000 counts
                 ·gc.time:            115.000 ms

Iteration   2: 1088257.815 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17960.935 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           74.000 counts
                 ·gc.time:            117.000 ms

Iteration   3: 1073511.903 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17722.084 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           73.000 counts
                 ·gc.time:            112.000 ms

Iteration   4: 1088891.754 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17975.874 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           74.000 counts
                 ·gc.time:            113.000 ms

Iteration   5: 1089233.182 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17967.464 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           74.000 counts
                 ·gc.time:            118.000 ms

# Processing profiler results: LinuxPerfAsmProfiler LinuxPerfProfiler 

# Run progress: 0.27% complete, ETA 04:36:27
# Fork: 2 of 3
# Preparing profilers: LinuxPerfProfiler LinuxPerfAsmProfiler 
# Profilers consume stdout and stderr from target VM, use -v EXTRA to copy to console
# Warmup Iteration   1: 1091253.099 ops/s
# Warmup Iteration   2: 1090417.685 ops/s
# Warmup Iteration   3: 1090019.947 ops/s
Iteration   1: 1083368.176 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17884.657 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           74.000 counts
                 ·gc.time:            118.000 ms

Iteration   2: 1080164.483 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17823.651 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           73.000 counts
                 ·gc.time:            114.000 ms

Iteration   3: 1082714.243 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17874.113 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           74.000 counts
                 ·gc.time:            117.000 ms

Iteration   4: 1084410.244 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17901.755 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           73.000 counts
                 ·gc.time:            116.000 ms

Iteration   5: 1078775.445 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17808.702 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           74.000 counts
                 ·gc.time:            117.000 ms

# Processing profiler results: LinuxPerfAsmProfiler LinuxPerfProfiler 

# Run progress: 0.54% complete, ETA 04:34:38
# Fork: 3 of 3
# Preparing profilers: LinuxPerfProfiler LinuxPerfAsmProfiler 
# Profilers consume stdout and stderr from target VM, use -v EXTRA to copy to console
# Warmup Iteration   1: 1086920.405 ops/s
# Warmup Iteration   2: 1089833.413 ops/s
# Warmup Iteration   3: 1093977.898 ops/s
Iteration   1: 1087483.933 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17952.454 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           74.000 counts
                 ·gc.time:            116.000 ms

Iteration   2: 1080625.760 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17828.696 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           74.000 counts
                 ·gc.time:            118.000 ms

Iteration   3: 1078023.897 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17796.556 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           73.000 counts
                 ·gc.time:            116.000 ms

Iteration   4: 1080696.795 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17840.668 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           73.000 counts
                 ·gc.time:            116.000 ms

Iteration   5: 1076907.649 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17777.037 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           73.000 counts
                 ·gc.time:            115.000 ms

# Processing profiler results: LinuxPerfAsmProfiler LinuxPerfProfiler 


Result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.arrayCopy":
  1082807.232 ±(99.9%) 5331.660 ops/s [Average]
  (min, avg, max) = (1073511.903, 1082807.232, 1089233.182), stdev = 4987.238
  CI (99.9%): [1077475.572, 1088138.892] (assumes normal distribution)

Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.arrayCopy:·asm":
PrintAssembly processed: 50152 total address lines.
Perf output processed (skipped 17.614 seconds):
 Column 1: cycles (22496 events)

Hottest code regions (>10.00% "cycles" events):
 Event counts are percents of total event count.

....[Hottest Region 1]..............................................................................
c2, level 4, me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub, version 5, compile id 627 

            0x00007f714430aa94: ; implicit exception: dispatches to 0x00007f714430acec
            0x00007f714430aa94: 450f b693 
            0x00007f714430aa98: ;*getfield isDone {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@30 (line 121)
            0x00007f714430aa98: 9500 0000 | 4585 d20f | 85f7 0100 | 0041 ba01 | 0000 004c | 8954 2418 | e924 0100 | 0066 6666 
            0x00007f714430aab8: 0f1f 8400 
            0x00007f714430aabc: ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@33 (line 121)
            0x00007f714430aabc: 0000 0000 | 4d89 97b8 | 0100 0041 | 0f0d 8ac0 | 0000 0048 | c700 0100 | 0000 410f | 0d8a 0001 
            0x00007f714430aadc: ;   {metadata(&apos;java/lang/String&apos;[])}
            0x00007f714430aadc: 0000 c740 | 0820 ec00 | 0041 0f0d | 8a40 0100 | 00c7 400c | e410 0000 | 410f 0d8a | 8001 0000 
   0.65%    0x00007f714430aafc: 4889 6c24 | 404c 895c | 2448 4c89 | 0424 4889 
            0x00007f714430ab0c: ;*invokestatic copyOf {reexecute=0 rethrow=0 return_oop=0}
                                ; - java.util.Arrays::copyOf@6 (line 3482)
                                ; - me.andreasmelone.benchmarks.ArrayCopyBenchmark::arrayCopy@6 (line 15)
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@17 (line 119)
            0x00007f714430ab0c: 5c24 0848 | 8bf8 4881 | c7d8 2100 | 0048 8bf0 | 4883 c610 | 488b d84c | 8b54 2418 
   0.03%    0x00007f714430ab28: ;*ladd {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@26 (line 120)
   0.03%    0x00007f714430ab28: 4983 c201 | 4c89 5424 | 18b9 3904 | 0000 c5fd | efc0 e90d | 0000 00c5 | fe7f 07c5 | fe7f 4720 
  24.32%    0x00007f714430ab48: 4883 c740 | 4883 e908 | 7ded 4883 | c104 7c0c | c5fe 7f07 | 4883 c720 | 4883 e904 | 4883 c104 
            0x00007f714430ab68: 7e17 48c7 | c0ff ffff | ffc4 e2f0 | f5c0 c4e1 | fb92 f862 | f1fe 2f7f | 0748 8b7c | 2408 ba72 
            0x00007f714430ab88: 0800 0049 | bac0 8fd6 | 4371 7f00 | 0041 ffd2 
   0.02%    0x00007f714430ab98: ;   {other}
   0.02%    0x00007f714430ab98: 0f1f 8400 
            0x00007f714430ab9c: ;*invokestatic copyOf {reexecute=0 rethrow=0 return_oop=0}
                                ; - java.util.Arrays::copyOf@6 (line 3482)
                                ; - me.andreasmelone.benchmarks.ArrayCopyBenchmark::arrayCopy@6 (line 15)
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@17 (line 119)
            0x00007f714430ab9c: 0000 0000 | 4c8b 5424 | 4845 0fb6 | 9a95 0000 
            0x00007f714430abac: ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@33 (line 121)
            0x00007f714430abac: 004d 8b97 | 5804 0000 
   0.01%    0x00007f714430abb4: ;   {oop(a &apos;java/lang/String&apos;[2162] {0x000000008004c680})}
   0.01%    0x00007f714430abb4: 49b8 80c6 | 0480 0000 
            0x00007f714430abbc: ; ImmutableOopMap {r8=Oop [8]=Derived_oop_r8 [0]=Oop [64]=Oop [72]=Oop [80]=Oop }
                                ;*ifeq {reexecute=1 rethrow=0 return_oop=0}
                                ; - (reexecute) me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@33 (line 121)
                                ;   {poll}
            0x00007f714430abbc: 0000 4185 | 0245 85db | 756f 488b | 6c24 404c | 8b5c 2448 | 4c8b 0424 | 488b 5c24 | 0849 8b87 
            0x00007f714430abdc: b801 0000 | 4c8b d049 | 81c2 a043 
            0x00007f714430abe8: ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@33 (line 121)
            0x00007f714430abe8: 0000 4d3b | 97c8 0100 | 000f 82c9 | feff ff48 | 895c 2408 | 4c89 0424 | 4c89 5c24 | 4848 896c 
            0x00007f714430ac08: ;   {metadata(&apos;java/lang/String&apos;[])}
            0x00007f714430ac08: 2440 48be | 20ec 00f4 | 707f 0000 | bae4 1000 
            0x00007f714430ac18: ;   {oop(a &apos;java/lang/String&apos;[2162] {0x000000008004c680})}
            0x00007f714430ac18: 0048 bd80 | c604 8000 
            0x00007f714430ac20: ;   {runtime_call _new_array_Java}
            0x00007f714430ac20: 0000 00e8 
            0x00007f714430ac24: ; ImmutableOopMap {rbp=Oop [8]=Derived_oop_rbp [0]=Oop [64]=Oop [72]=Oop [80]=Oop }
                                ;*invokestatic copyOf {reexecute=1 rethrow=0 return_oop=1}
                                ; - (reexecute) java.util.Arrays::copyOf@6 (line 3482)
                                ; - me.andreasmelone.benchmarks.ArrayCopyBenchmark::arrayCopy@6 (line 15)
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@17 (line 119)
....................................................................................................
  57.99%  <total for region 1>

....[Hottest Region 2]..............................................................................
runtime stub, StubRoutines::jint_disjoint_arraycopy_avx3 

            0x00007f7143d691e0: 498b c349 | b8ff ffff | ffff ffff | ffc4 42f8 | f5c0 c4c1 | fb92 d062 | f17e aa6f | 0c8f 62f1 
            0x00007f7143d69200: 7e2a 7f0c | 8e49 8bcb | 4c8b c24d | 2bc3 4983 | f830 0f8c | b9fd ffff | 4983 e830 | 0f1f 4000 
            0x00007f7143d69220: c5fe 6f0c | 8fc5 fe7f | 0c8e c5fe | 6f4c 8f20 | c5fe 7f4c | 8e20 c5fe | 6f4c 8f40 | c5fe 7f4c 
            0x00007f7143d69240: 8e40 c5fe | 6f4c 8f60 | c5fe 7f4c | 8e60 c5fe | 6f8c 8f80 | 0000 00c5 | fe7f 8c8e | 8000 0000 
            0x00007f7143d69260: c5fe 6f8c | 8fa0 0000 | 00c5 fe7f | 8c8e a000 | 0000 4883 | c130 4983 | e830 7fa4 | 4983 c030 
            0x00007f7143d69280: e94c fdff | ff4d 8bd8 | 488b c648 | 8bf7 488b | f84c 8bc6 | 488b c749 | d1eb 498b | cbf3 48a5 
            0x00007f7143d692a0: 49c1 e303 | 49c1 eb02 | 488b f049 | 8bf8 498b | cb4c 8bc2 | 4d2b c3e9 | 15fd ffff | 4c8b de49 
            0x00007f7143d692c0: 83e3 3f0f | 8443 0000 | 0049 f7db | 4983 c340 | 49c1 eb02 | 498b c349 | b8ff ffff | ffff ffff 
            0x00007f7143d692e0: ffc4 42f8 | f5c0 c4c1 | fb92 d062 | f17e ca6f | 0c8f 62f1 | 7e4a 7f0c | 8e49 8bcb | 4c8b c24d 
            0x00007f7143d69300: 2bc3 4983 | f830 0f8c | 5600 0000 | 4983 e830 | 6666 660f | 1f84 0000 | 0000 0066 | 6666 9090 
   2.03%    0x00007f7143d69320: 62f1 fe48 | 6f0c 8f62 | f1fe 487f | 0c8e 62f1 | fe48 6f4c | 8f01 62f1 | fe48 7f4c | 8e01 62f1 
            0x00007f7143d69340: fe48 6f4c | 8f02 62f1 | fe48 7f4c | 8e02 4883 | c130 4983 | e830 7fc8 | 4983 c030 | 0f8e a001 
            0x00007f7143d69360: 0000 4983 | f808 7f27 | 48b8 ffff | ffff ffff | ffff c4e2 | b8f5 c0c4 | e1fb 92d0 | 62f1 7eaa 
            0x00007f7143d69380: 6f0c 8f62 | f17e 2a7f | 0c8e e973 | 0100 0049 | 83f8 107f | 2748 b8ff | ffff ffff | ffff ffc4 
            0x00007f7143d693a0: e2b8 f5c0 | c4e1 fb92 | d062 f17e | ca6f 0c8f | 62f1 7e4a | 7f0c 8ee9 | 4601 0000 | 4983 f818 
   0.01%    0x00007f7143d693c0: 7f3b 62f1 | fe48 6f0c | 8f62 f1fe | 487f 0c8e | 4983 e810 | 48b8 ffff | ffff ffff | ffff c4e2 
            0x00007f7143d693e0: b8f5 c0c4 | e1fb 92d0 | 62f1 7eaa | 6f4c 8f02 | 62f1 7e2a | 7f4c 8e02 | e905 0100 | 0049 83f8 
            0x00007f7143d69400: 207f 4762 | f1fe 486f | 0c8f 62f1 | fe48 7f0c | 8ec5 fe6f | 4c8f 40c5 | fe7f 4c8e | 4049 83e8 
            0x00007f7143d69420: 1848 b8ff | ffff ffff | ffff ffc4 | e2b8 f5c0 | c4e1 fb92 | d062 f17e | aa6f 4c8f | 0362 f17e 
            0x00007f7143d69440: 2a7f 4c8e | 03e9 b800 | 0000 4983 | f828 7f4b | 62f1 fe48 | 6f0c 8f62 | f1fe 487f | 0c8e 62f1 
            0x00007f7143d69460: fe48 6f4c | 8f01 62f1 | fe48 7f4c | 8e01 4983 | e820 48b8 | ffff ffff | ffff ffff | c4e2 b8f5 
            0x00007f7143d69480: c0c4 e1fb | 92d0 62f1 | 7eaa 6f4c | 8f04 62f1 | 7e2a 7f4c | 8e04 e967 | 0000 0049 | 83f8 300f 
            0x00007f7143d694a0: 8f16 fdff | ff62 f1fe | 486f 0c8f | 62f1 fe48 | 7f0c 8e62 | f1fe 486f | 4c8f 0162 | f1fe 487f 
            0x00007f7143d694c0: 4c8e 01c5 | fe6f 8c8f | 8000 0000 | c5fe 7f8c | 8e80 0000 | 0049 83e8 | 2848 b8ff | ffff ffff 
....................................................................................................
  29.23%  <total for region 2>

....[Hottest Regions]...............................................................................
  57.99%          c2, level 4  me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub, version 5, compile id 627 
  29.23%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   1.74%  ld-musl-x86_64.so.1  memset 
   0.98%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   0.81%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   0.58%            libjvm.so  [unknown] 
   0.46%            libjvm.so  [unknown] 
   0.40%            libjvm.so  [unknown] 
   0.39%            libjvm.so  [unknown] 
   0.37%            libjvm.so  [unknown] 
   0.34%            libjvm.so  [unknown] 
   0.25%            libjvm.so  [unknown] 
   0.19%            libjvm.so  [unknown] 
   0.14%            libjvm.so  [unknown] 
   0.12%            libjvm.so  [unknown] 
   0.12%            libjvm.so  [unknown] 
   0.09%            libjvm.so  [unknown] 
   0.09%            libjvm.so  [unknown] 
   0.08%            libjvm.so  [unknown] 
   0.08%  ld-musl-x86_64.so.1  pthread_mutex_lock 
   5.55%  <...other 530 warm regions...>
....................................................................................................
 100.00%  <totals>

....[Hottest Methods (after inlining)]..............................................................
  57.99%          c2, level 4  me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub, version 5, compile id 627 
  31.17%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   5.68%            libjvm.so  [unknown] 
   1.76%  ld-musl-x86_64.so.1  memset 
   1.24%                       <unknown> 
   0.08%  ld-musl-x86_64.so.1  pthread_mutex_lock 
   0.08%  ld-musl-x86_64.so.1  pthread_mutex_timedlock 
   0.08%    [kernel.kallsyms]  queued_spin_lock_slowpath 
   0.07%               [vdso]  __vdso_clock_gettime 
   0.07%  ld-musl-x86_64.so.1  sem_timedwait 
   0.07%  ld-musl-x86_64.so.1  __tls_get_addr 
   0.06%    [kernel.kallsyms]  do_syscall_64 
   0.05%    [kernel.kallsyms]  asm_sysvec_apic_timer_interrupt 
   0.05%  ld-musl-x86_64.so.1  [unknown] 
   0.05%    [kernel.kallsyms]  clear_bhb_loop 
   0.04%    [kernel.kallsyms]  native_write_msr 
   0.04%  ld-musl-x86_64.so.1  pthread_mutex_unlock 
   0.04%    [kernel.kallsyms]  entry_SYSCALL_64 
   0.03%    [kernel.kallsyms]  mutex_lock 
   0.03%    [kernel.kallsyms]  _raw_spin_lock_irqsave 
   1.32%  <...other 174 warm methods...>
....................................................................................................
 100.00%  <totals>

....[Distribution by Source]........................................................................
  57.99%          c2, level 4
  31.17%         runtime stub
   5.68%            libjvm.so
   2.28%  ld-musl-x86_64.so.1
   1.52%    [kernel.kallsyms]
   1.24%                     
   0.07%               [vdso]
   0.02%          interpreter
   0.00%               kernel
   0.00%               [ext4]
   0.00%       perf-23251.map
....................................................................................................
 100.00%  <totals>

PrintAssembly processed: 48756 total address lines.
Perf output processed (skipped 17.618 seconds):
 Column 1: cycles (24185 events)

Hottest code regions (>10.00% "cycles" events):
 Event counts are percents of total event count.

....[Hottest Region 1]..............................................................................
c2, level 4, me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub, version 5, compile id 635 

            0x00007f243b30cf14: ; implicit exception: dispatches to 0x00007f243b30d16c
            0x00007f243b30cf14: 450f b693 
            0x00007f243b30cf18: ;*getfield isDone {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@30 (line 121)
            0x00007f243b30cf18: 9500 0000 | 4585 d20f | 85f7 0100 | 0041 ba01 | 0000 004c | 8954 2418 | e924 0100 | 0066 6666 
            0x00007f243b30cf38: 0f1f 8400 
            0x00007f243b30cf3c: ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@33 (line 121)
            0x00007f243b30cf3c: 0000 0000 | 4d89 97b8 | 0100 0041 | 0f0d 8ac0 | 0000 0048 | c700 0100 | 0000 410f | 0d8a 0001 
            0x00007f243b30cf5c: ;   {metadata(&apos;java/lang/String&apos;[])}
            0x00007f243b30cf5c: 0000 c740 | 0820 ec00 | 0041 0f0d | 8a40 0100 | 00c7 400c | e410 0000 | 410f 0d8a | 8001 0000 
   0.55%    0x00007f243b30cf7c: 4889 6c24 | 404c 895c | 2448 4c89 | 0424 4889 
            0x00007f243b30cf8c: ;*invokestatic copyOf {reexecute=0 rethrow=0 return_oop=0}
                                ; - java.util.Arrays::copyOf@6 (line 3482)
                                ; - me.andreasmelone.benchmarks.ArrayCopyBenchmark::arrayCopy@6 (line 15)
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@17 (line 119)
            0x00007f243b30cf8c: 5c24 0848 | 8bf8 4881 | c7d8 2100 | 0048 8bf0 | 4883 c610 | 488b d84c | 8b54 2418 
   0.02%    0x00007f243b30cfa8: ;*ladd {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@26 (line 120)
   0.02%    0x00007f243b30cfa8: 4983 c201 | 4c89 5424 | 18b9 3904 | 0000 c5fd | efc0 e90d | 0000 00c5 | fe7f 07c5 | fe7f 4720 
  24.20%    0x00007f243b30cfc8: 4883 c740 | 4883 e908 | 7ded 4883 | c104 7c0c | c5fe 7f07 | 4883 c720 | 4883 e904 | 4883 c104 
            0x00007f243b30cfe8: 7e17 48c7 | c0ff ffff | ffc4 e2f0 | f5c0 c4e1 | fb92 f862 | f1fe 2f7f | 0748 8b7c | 2408 ba72 
            0x00007f243b30d008: 0800 0049 | bac0 8fd6 | 3a24 7f00 | 0041 ffd2 
   0.00%    0x00007f243b30d018: ;   {other}
   0.00%    0x00007f243b30d018: 0f1f 8400 
            0x00007f243b30d01c: ;*invokestatic copyOf {reexecute=0 rethrow=0 return_oop=0}
                                ; - java.util.Arrays::copyOf@6 (line 3482)
                                ; - me.andreasmelone.benchmarks.ArrayCopyBenchmark::arrayCopy@6 (line 15)
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@17 (line 119)
            0x00007f243b30d01c: 0000 0000 | 4c8b 5424 | 4845 0fb6 | 9a95 0000 
            0x00007f243b30d02c: ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@33 (line 121)
            0x00007f243b30d02c: 004d 8b97 | 5804 0000 
   0.01%    0x00007f243b30d034: ;   {oop(a &apos;java/lang/String&apos;[2162] {0x0000000080003870})}
   0.01%    0x00007f243b30d034: 49b8 7038 | 0080 0000 
            0x00007f243b30d03c: ; ImmutableOopMap {r8=Oop [8]=Derived_oop_r8 [0]=Oop [64]=Oop [72]=Oop [80]=Oop }
                                ;*ifeq {reexecute=1 rethrow=0 return_oop=0}
                                ; - (reexecute) me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@33 (line 121)
                                ;   {poll}
            0x00007f243b30d03c: 0000 4185 | 0245 85db | 756f 488b | 6c24 404c | 8b5c 2448 | 4c8b 0424 | 488b 5c24 | 0849 8b87 
            0x00007f243b30d05c: b801 0000 | 4c8b d049 | 81c2 a043 
            0x00007f243b30d068: ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@33 (line 121)
            0x00007f243b30d068: 0000 4d3b | 97c8 0100 | 000f 82c9 | feff ff48 | 895c 2408 | 4c89 0424 | 4c89 5c24 | 4848 896c 
            0x00007f243b30d088: ;   {metadata(&apos;java/lang/String&apos;[])}
            0x00007f243b30d088: 2440 48be | 20ec 00eb | 237f 0000 | bae4 1000 
            0x00007f243b30d098: ;   {oop(a &apos;java/lang/String&apos;[2162] {0x0000000080003870})}
            0x00007f243b30d098: 0048 bd70 | 3800 8000 
            0x00007f243b30d0a0: ;   {runtime_call _new_array_Java}
            0x00007f243b30d0a0: 0000 00e8 
            0x00007f243b30d0a4: ; ImmutableOopMap {rbp=Oop [8]=Derived_oop_rbp [0]=Oop [64]=Oop [72]=Oop [80]=Oop }
                                ;*invokestatic copyOf {reexecute=1 rethrow=0 return_oop=1}
                                ; - (reexecute) java.util.Arrays::copyOf@6 (line 3482)
                                ; - me.andreasmelone.benchmarks.ArrayCopyBenchmark::arrayCopy@6 (line 15)
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@17 (line 119)
....................................................................................................
  57.83%  <total for region 1>

....[Hottest Region 2]..............................................................................
runtime stub, StubRoutines::jint_disjoint_arraycopy_avx3 

            0x00007f243ad69180: 8f80 0000 | 00c5 fe7f | 8c8e 8000 | 0000 4983 | e828 48b8 | ffff ffff | ffff ffff | c4e2 b8f5 
            0x00007f243ad691a0: c0c4 e1fb | 92d0 62f1 | 7eaa 6f4c | 8f05 62f1 | 7e2a 7f4c | 8e05 e947 | 0300 0048 | 81fa 0004 
            0x00007f243ad691c0: 0000 0f8d | f400 0000 | 4c8b de49 | 83e3 1f0f | 8443 0000 | 0049 f7db | 4983 c320 | 49c1 eb02 
            0x00007f243ad691e0: 498b c349 | b8ff ffff | ffff ffff | ffc4 42f8 | f5c0 c4c1 | fb92 d062 | f17e aa6f | 0c8f 62f1 
            0x00007f243ad69200: 7e2a 7f0c | 8e49 8bcb | 4c8b c24d | 2bc3 4983 | f830 0f8c | b9fd ffff | 4983 e830 | 0f1f 4000 
            0x00007f243ad69220: c5fe 6f0c | 8fc5 fe7f | 0c8e c5fe | 6f4c 8f20 | c5fe 7f4c | 8e20 c5fe | 6f4c 8f40 | c5fe 7f4c 
            0x00007f243ad69240: 8e40 c5fe | 6f4c 8f60 | c5fe 7f4c | 8e60 c5fe | 6f8c 8f80 | 0000 00c5 | fe7f 8c8e | 8000 0000 
            0x00007f243ad69260: c5fe 6f8c | 8fa0 0000 | 00c5 fe7f | 8c8e a000 | 0000 4883 | c130 4983 | e830 7fa4 | 4983 c030 
            0x00007f243ad69280: e94c fdff | ff4d 8bd8 | 488b c648 | 8bf7 488b | f84c 8bc6 | 488b c749 | d1eb 498b | cbf3 48a5 
            0x00007f243ad692a0: 49c1 e303 | 49c1 eb02 | 488b f049 | 8bf8 498b | cb4c 8bc2 | 4d2b c3e9 | 15fd ffff | 4c8b de49 
            0x00007f243ad692c0: 83e3 3f0f | 8443 0000 | 0049 f7db | 4983 c340 | 49c1 eb02 | 498b c349 | b8ff ffff | ffff ffff 
            0x00007f243ad692e0: ffc4 42f8 | f5c0 c4c1 | fb92 d062 | f17e ca6f | 0c8f 62f1 | 7e4a 7f0c | 8e49 8bcb | 4c8b c24d 
            0x00007f243ad69300: 2bc3 4983 | f830 0f8c | 5600 0000 | 4983 e830 | 6666 660f | 1f84 0000 | 0000 0066 | 6666 9090 
   1.08%    0x00007f243ad69320: 62f1 fe48 | 6f0c 8f62 | f1fe 487f | 0c8e 62f1 | fe48 6f4c | 8f01 62f1 | fe48 7f4c | 8e01 62f1 
            0x00007f243ad69340: fe48 6f4c | 8f02 62f1 | fe48 7f4c | 8e02 4883 | c130 4983 | e830 7fc8 | 4983 c030 | 0f8e a001 
            0x00007f243ad69360: 0000 4983 | f808 7f27 | 48b8 ffff | ffff ffff | ffff c4e2 | b8f5 c0c4 | e1fb 92d0 | 62f1 7eaa 
            0x00007f243ad69380: 6f0c 8f62 | f17e 2a7f | 0c8e e973 | 0100 0049 | 83f8 107f | 2748 b8ff | ffff ffff | ffff ffc4 
            0x00007f243ad693a0: e2b8 f5c0 | c4e1 fb92 | d062 f17e | ca6f 0c8f | 62f1 7e4a | 7f0c 8ee9 | 4601 0000 | 4983 f818 
            0x00007f243ad693c0: 7f3b 62f1 | fe48 6f0c | 8f62 f1fe | 487f 0c8e | 4983 e810 | 48b8 ffff | ffff ffff | ffff c4e2 
            0x00007f243ad693e0: b8f5 c0c4 | e1fb 92d0 | 62f1 7eaa | 6f4c 8f02 | 62f1 7e2a | 7f4c 8e02 | e905 0100 | 0049 83f8 
            0x00007f243ad69400: 207f 4762 | f1fe 486f | 0c8f 62f1 | fe48 7f0c | 8ec5 fe6f | 4c8f 40c5 | fe7f 4c8e | 4049 83e8 
            0x00007f243ad69420: 1848 b8ff | ffff ffff | ffff ffc4 | e2b8 f5c0 | c4e1 fb92 | d062 f17e | aa6f 4c8f | 0362 f17e 
            0x00007f243ad69440: 2a7f 4c8e | 03e9 b800 | 0000 4983 | f828 7f4b | 62f1 fe48 | 6f0c 8f62 | f1fe 487f | 0c8e 62f1 
            0x00007f243ad69460: fe48 6f4c | 8f01 62f1 | fe48 7f4c | 8e01 4983 | e820 48b8 | ffff ffff | ffff ffff | c4e2 b8f5 
            0x00007f243ad69480: c0c4 e1fb | 92d0 62f1 | 7eaa 6f4c | 8f04 62f1 | 7e2a 7f4c | 8e04 e967 | 0000 0049 | 83f8 300f 
            0x00007f243ad694a0: 8f16 fdff | ff62 f1fe | 486f 0c8f | 62f1 fe48 | 7f0c 8e62 | f1fe 486f | 4c8f 0162 | f1fe 487f 
            0x00007f243ad694c0: 4c8e 01c5 | fe6f 8c8f | 8000 0000 | c5fe 7f8c | 8e80 0000 | 0049 83e8 | 2848 b8ff | ffff ffff 
....................................................................................................
  30.97%  <total for region 2>

....[Hottest Regions]...............................................................................
  57.83%          c2, level 4  me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub, version 5, compile id 635 
  30.97%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   1.58%  ld-musl-x86_64.so.1  memset 
   0.80%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   0.43%            libjvm.so  [unknown] 
   0.41%            libjvm.so  [unknown] 
   0.36%            libjvm.so  [unknown] 
   0.34%            libjvm.so  [unknown] 
   0.31%            libjvm.so  [unknown] 
   0.24%            libjvm.so  [unknown] 
   0.24%            libjvm.so  [unknown] 
   0.18%            libjvm.so  [unknown] 
   0.17%            libjvm.so  [unknown] 
   0.16%            libjvm.so  [unknown] 
   0.12%            libjvm.so  [unknown] 
   0.11%            libjvm.so  [unknown] 
   0.11%            libjvm.so  [unknown] 
   0.10%            libjvm.so  [unknown] 
   0.09%            libjvm.so  [unknown] 
   0.09%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   5.38%  <...other 554 warm regions...>
....................................................................................................
 100.00%  <totals>

....[Hottest Methods (after inlining)]..............................................................
  57.83%          c2, level 4  me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub, version 5, compile id 635 
  31.99%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   6.19%            libjvm.so  [unknown] 
   1.58%  ld-musl-x86_64.so.1  memset 
   0.38%                       <unknown> 
   0.08%               [vdso]  __vdso_clock_gettime 
   0.07%  ld-musl-x86_64.so.1  __tls_get_addr 
   0.06%  ld-musl-x86_64.so.1  pthread_mutex_lock 
   0.06%  ld-musl-x86_64.so.1  pthread_mutex_unlock 
   0.06%  ld-musl-x86_64.so.1  sem_timedwait 
   0.06%    [kernel.kallsyms]  mutex_unlock 
   0.05%    [kernel.kallsyms]  clear_bhb_loop 
   0.05%    [kernel.kallsyms]  asm_sysvec_apic_timer_interrupt 
   0.05%  ld-musl-x86_64.so.1  [unknown] 
   0.04%    [kernel.kallsyms]  queued_spin_lock_slowpath 
   0.04%    [kernel.kallsyms]  update_load_avg 
   0.04%    [kernel.kallsyms]  perf_adjust_freq_unthr_context 
   0.03%  ld-musl-x86_64.so.1  syscall 
   0.03%    [kernel.kallsyms]  futex_q_lock 
   0.03%    [kernel.kallsyms]  available_idle_cpu 
   1.28%  <...other 171 warm methods...>
....................................................................................................
 100.00%  <totals>

....[Distribution by Source]........................................................................
  57.83%          c2, level 4
  31.99%         runtime stub
   6.19%            libjvm.so
   2.00%  ld-musl-x86_64.so.1
   1.51%    [kernel.kallsyms]
   0.38%                     
   0.08%               [vdso]
   0.01%          interpreter
   0.00%               kernel
   0.00%     Unknown, level 0
....................................................................................................
 100.00%  <totals>

PrintAssembly processed: 50122 total address lines.
Perf output processed (skipped 17.595 seconds):
 Column 1: cycles (22898 events)

Hottest code regions (>10.00% "cycles" events):
 Event counts are percents of total event count.

....[Hottest Region 1]..............................................................................
c2, level 4, me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub, version 5, compile id 649 

            0x00007ff8a470c094: ; implicit exception: dispatches to 0x00007ff8a470c2ec
            0x00007ff8a470c094: 450f b693 
            0x00007ff8a470c098: ;*getfield isDone {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@30 (line 121)
            0x00007ff8a470c098: 9500 0000 | 4585 d20f | 85f7 0100 | 0041 ba01 | 0000 004c | 8954 2418 | e924 0100 | 0066 6666 
            0x00007ff8a470c0b8: 0f1f 8400 
            0x00007ff8a470c0bc: ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@33 (line 121)
            0x00007ff8a470c0bc: 0000 0000 | 4d89 97b8 | 0100 0041 | 0f0d 8ac0 | 0000 0048 | c700 0100 | 0000 410f | 0d8a 0001 
            0x00007ff8a470c0dc: ;   {metadata(&apos;java/lang/String&apos;[])}
            0x00007ff8a470c0dc: 0000 c740 | 0820 ec00 | 0041 0f0d | 8a40 0100 | 00c7 400c | e410 0000 | 410f 0d8a | 8001 0000 
   0.52%    0x00007ff8a470c0fc: 4889 6c24 | 404c 895c | 2448 4c89 | 0424 4889 
            0x00007ff8a470c10c: ;*invokestatic copyOf {reexecute=0 rethrow=0 return_oop=0}
                                ; - java.util.Arrays::copyOf@6 (line 3482)
                                ; - me.andreasmelone.benchmarks.ArrayCopyBenchmark::arrayCopy@6 (line 15)
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@17 (line 119)
            0x00007ff8a470c10c: 5c24 0848 | 8bf8 4881 | c7d8 2100 | 0048 8bf0 | 4883 c610 | 488b d84c | 8b54 2418 
   0.02%    0x00007ff8a470c128: ;*ladd {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@26 (line 120)
   0.02%    0x00007ff8a470c128: 4983 c201 | 4c89 5424 | 18b9 3904 | 0000 c5fd | efc0 e90d | 0000 00c5 | fe7f 07c5 | fe7f 4720 
  23.96%    0x00007ff8a470c148: 4883 c740 | 4883 e908 | 7ded 4883 | c104 7c0c | c5fe 7f07 | 4883 c720 | 4883 e904 | 4883 c104 
            0x00007ff8a470c168: 7e17 48c7 | c0ff ffff | ffc4 e2f0 | f5c0 c4e1 | fb92 f862 | f1fe 2f7f | 0748 8b7c | 2408 ba72 
            0x00007ff8a470c188: 0800 0049 | bac0 8f16 | a4f8 7f00 | 0041 ffd2 
   0.01%    0x00007ff8a470c198: ;   {other}
   0.01%    0x00007ff8a470c198: 0f1f 8400 
            0x00007ff8a470c19c: ;*invokestatic copyOf {reexecute=0 rethrow=0 return_oop=0}
                                ; - java.util.Arrays::copyOf@6 (line 3482)
                                ; - me.andreasmelone.benchmarks.ArrayCopyBenchmark::arrayCopy@6 (line 15)
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@17 (line 119)
            0x00007ff8a470c19c: 0000 0000 | 4c8b 5424 | 4845 0fb6 | 9a95 0000 
            0x00007ff8a470c1ac: ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@33 (line 121)
            0x00007ff8a470c1ac: 004d 8b97 | 5804 0000 
   0.16%    0x00007ff8a470c1b4: ;   {oop(a &apos;java/lang/String&apos;[2162] {0x000000008004a640})}
   0.16%    0x00007ff8a470c1b4: 49b8 40a6 | 0480 0000 
            0x00007ff8a470c1bc: ; ImmutableOopMap {r8=Oop [8]=Derived_oop_r8 [0]=Oop [64]=Oop [72]=Oop [80]=Oop }
                                ;*ifeq {reexecute=1 rethrow=0 return_oop=0}
                                ; - (reexecute) me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@33 (line 121)
                                ;   {poll}
            0x00007ff8a470c1bc: 0000 4185 | 0245 85db | 756f 488b | 6c24 404c | 8b5c 2448 | 4c8b 0424 | 488b 5c24 | 0849 8b87 
            0x00007ff8a470c1dc: b801 0000 | 4c8b d049 | 81c2 a043 
            0x00007ff8a470c1e8: ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub@33 (line 121)
            0x00007ff8a470c1e8: 0000 4d3b | 97c8 0100 | 000f 82c9 | feff ff48 | 895c 2408 | 4c89 0424 | 4c89 5c24 | 4848 896c 
            0x00007ff8a470c208: ;   {metadata(&apos;java/lang/String&apos;[])}
            0x00007ff8a470c208: 2440 48be | 20ec 0054 | f87f 0000 | bae4 1000 
            0x00007ff8a470c218: ;   {oop(a &apos;java/lang/String&apos;[2162] {0x000000008004a640})}
            0x00007ff8a470c218: 0048 bd40 | a604 8000 
            0x00007ff8a470c220: ;   {runtime_call _new_array_Java}
            0x00007ff8a470c220: 0000 00e8 
            0x00007ff8a470c224: ; ImmutableOopMap {rbp=Oop [8]=Derived_oop_rbp [0]=Oop [64]=Oop [72]=Oop [80]=Oop }
....................................................................................................
  57.65%  <total for region 1>

....[Hottest Region 2]..............................................................................
runtime stub, StubRoutines::jint_disjoint_arraycopy_avx3 

            0x00007ff8a4169180: 8f80 0000 | 00c5 fe7f | 8c8e 8000 | 0000 4983 | e828 48b8 | ffff ffff | ffff ffff | c4e2 b8f5 
            0x00007ff8a41691a0: c0c4 e1fb | 92d0 62f1 | 7eaa 6f4c | 8f05 62f1 | 7e2a 7f4c | 8e05 e947 | 0300 0048 | 81fa 0004 
            0x00007ff8a41691c0: 0000 0f8d | f400 0000 | 4c8b de49 | 83e3 1f0f | 8443 0000 | 0049 f7db | 4983 c320 | 49c1 eb02 
            0x00007ff8a41691e0: 498b c349 | b8ff ffff | ffff ffff | ffc4 42f8 | f5c0 c4c1 | fb92 d062 | f17e aa6f | 0c8f 62f1 
            0x00007ff8a4169200: 7e2a 7f0c | 8e49 8bcb | 4c8b c24d | 2bc3 4983 | f830 0f8c | b9fd ffff | 4983 e830 | 0f1f 4000 
            0x00007ff8a4169220: c5fe 6f0c | 8fc5 fe7f | 0c8e c5fe | 6f4c 8f20 | c5fe 7f4c | 8e20 c5fe | 6f4c 8f40 | c5fe 7f4c 
            0x00007ff8a4169240: 8e40 c5fe | 6f4c 8f60 | c5fe 7f4c | 8e60 c5fe | 6f8c 8f80 | 0000 00c5 | fe7f 8c8e | 8000 0000 
            0x00007ff8a4169260: c5fe 6f8c | 8fa0 0000 | 00c5 fe7f | 8c8e a000 | 0000 4883 | c130 4983 | e830 7fa4 | 4983 c030 
            0x00007ff8a4169280: e94c fdff | ff4d 8bd8 | 488b c648 | 8bf7 488b | f84c 8bc6 | 488b c749 | d1eb 498b | cbf3 48a5 
            0x00007ff8a41692a0: 49c1 e303 | 49c1 eb02 | 488b f049 | 8bf8 498b | cb4c 8bc2 | 4d2b c3e9 | 15fd ffff | 4c8b de49 
            0x00007ff8a41692c0: 83e3 3f0f | 8443 0000 | 0049 f7db | 4983 c340 | 49c1 eb02 | 498b c349 | b8ff ffff | ffff ffff 
            0x00007ff8a41692e0: ffc4 42f8 | f5c0 c4c1 | fb92 d062 | f17e ca6f | 0c8f 62f1 | 7e4a 7f0c | 8e49 8bcb | 4c8b c24d 
            0x00007ff8a4169300: 2bc3 4983 | f830 0f8c | 5600 0000 | 4983 e830 | 6666 660f | 1f84 0000 | 0000 0066 | 6666 9090 
   2.08%    0x00007ff8a4169320: 62f1 fe48 | 6f0c 8f62 | f1fe 487f | 0c8e 62f1 | fe48 6f4c | 8f01 62f1 | fe48 7f4c | 8e01 62f1 
            0x00007ff8a4169340: fe48 6f4c | 8f02 62f1 | fe48 7f4c | 8e02 4883 | c130 4983 | e830 7fc8 | 4983 c030 | 0f8e a001 
            0x00007ff8a4169360: 0000 4983 | f808 7f27 | 48b8 ffff | ffff ffff | ffff c4e2 | b8f5 c0c4 | e1fb 92d0 | 62f1 7eaa 
            0x00007ff8a4169380: 6f0c 8f62 | f17e 2a7f | 0c8e e973 | 0100 0049 | 83f8 107f | 2748 b8ff | ffff ffff | ffff ffc4 
            0x00007ff8a41693a0: e2b8 f5c0 | c4e1 fb92 | d062 f17e | ca6f 0c8f | 62f1 7e4a | 7f0c 8ee9 | 4601 0000 | 4983 f818 
   0.00%    0x00007ff8a41693c0: 7f3b 62f1 | fe48 6f0c | 8f62 f1fe | 487f 0c8e | 4983 e810 | 48b8 ffff | ffff ffff | ffff c4e2 
            0x00007ff8a41693e0: b8f5 c0c4 | e1fb 92d0 | 62f1 7eaa | 6f4c 8f02 | 62f1 7e2a | 7f4c 8e02 | e905 0100 | 0049 83f8 
            0x00007ff8a4169400: 207f 4762 | f1fe 486f | 0c8f 62f1 | fe48 7f0c | 8ec5 fe6f | 4c8f 40c5 | fe7f 4c8e | 4049 83e8 
            0x00007ff8a4169420: 1848 b8ff | ffff ffff | ffff ffc4 | e2b8 f5c0 | c4e1 fb92 | d062 f17e | aa6f 4c8f | 0362 f17e 
            0x00007ff8a4169440: 2a7f 4c8e | 03e9 b800 | 0000 4983 | f828 7f4b | 62f1 fe48 | 6f0c 8f62 | f1fe 487f | 0c8e 62f1 
            0x00007ff8a4169460: fe48 6f4c | 8f01 62f1 | fe48 7f4c | 8e01 4983 | e820 48b8 | ffff ffff | ffff ffff | c4e2 b8f5 
            0x00007ff8a4169480: c0c4 e1fb | 92d0 62f1 | 7eaa 6f4c | 8f04 62f1 | 7e2a 7f4c | 8e04 e967 | 0000 0049 | 83f8 300f 
            0x00007ff8a41694a0: 8f16 fdff | ff62 f1fe | 486f 0c8f | 62f1 fe48 | 7f0c 8e62 | f1fe 486f | 4c8f 0162 | f1fe 487f 
            0x00007ff8a41694c0: 4c8e 01c5 | fe6f 8c8f | 8000 0000 | c5fe 7f8c | 8e80 0000 | 0049 83e8 | 2848 b8ff | ffff ffff 
....................................................................................................
  30.34%  <total for region 2>

....[Hottest Regions]...............................................................................
  57.65%          c2, level 4  me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub, version 5, compile id 649 
  30.34%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   1.76%  ld-musl-x86_64.so.1  memset 
   0.83%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   0.83%            libjvm.so  [unknown] 
   0.64%            libjvm.so  [unknown] 
   0.35%            libjvm.so  [unknown] 
   0.33%            libjvm.so  [unknown] 
   0.32%            libjvm.so  [unknown] 
   0.26%            libjvm.so  [unknown] 
   0.18%            libjvm.so  [unknown] 
   0.13%            libjvm.so  [unknown] 
   0.12%            libjvm.so  [unknown] 
   0.11%            libjvm.so  [unknown] 
   0.11%            libjvm.so  [unknown] 
   0.11%            libjvm.so  [unknown] 
   0.10%            libjvm.so  [unknown] 
   0.10%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   0.10%            libjvm.so  [unknown] 
   0.09%  ld-musl-x86_64.so.1  __tls_get_addr 
   5.55%  <...other 568 warm regions...>
....................................................................................................
 100.00%  <totals>

....[Hottest Methods (after inlining)]..............................................................
  57.66%          c2, level 4  me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_arrayCopy_jmhTest::arrayCopy_thrpt_jmhStub, version 5, compile id 649 
  31.41%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   6.60%            libjvm.so  [unknown] 
   1.77%  ld-musl-x86_64.so.1  memset 
   0.44%                       <unknown> 
   0.09%  ld-musl-x86_64.so.1  __tls_get_addr 
   0.07%  ld-musl-x86_64.so.1  sem_timedwait 
   0.06%  ld-musl-x86_64.so.1  pthread_mutex_lock 
   0.06%    [kernel.kallsyms]  asm_sysvec_apic_timer_interrupt 
   0.06%    [kernel.kallsyms]  clear_bhb_loop 
   0.05%               [vdso]  __vdso_clock_gettime 
   0.05%    [kernel.kallsyms]  native_write_msr 
   0.05%    [kernel.kallsyms]  sync_regs 
   0.05%  ld-musl-x86_64.so.1  pthread_mutex_unlock 
   0.04%  ld-musl-x86_64.so.1  pthread_mutex_timedlock 
   0.03%    [kernel.kallsyms]  mutex_unlock 
   0.03%    [kernel.kallsyms]  entry_SYSCALL_64 
   0.03%    [kernel.kallsyms]  queued_spin_lock_slowpath 
   0.03%    [kernel.kallsyms]  sched_balance_update_blocked_averages 
   0.03%    [kernel.kallsyms]  task_tick_mm_cid 
   1.39%  <...other 193 warm methods...>
....................................................................................................
 100.00%  <totals>

....[Distribution by Source]........................................................................
  57.66%          c2, level 4
  31.41%         runtime stub
   6.60%            libjvm.so
   2.22%  ld-musl-x86_64.so.1
   1.55%    [kernel.kallsyms]
   0.44%                     
   0.05%               [vdso]
   0.04%          interpreter
   0.01%          c1, level 3
   0.00%          libz.so.1.4
   0.00%               kernel
....................................................................................................
 100.00%  <totals>


Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.arrayCopy:·class.load":
  ≈ 0 classes/sec

Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.arrayCopy:·class.load.norm":
  ≈ 0 classes/op

Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.arrayCopy:·class.unload":
  ≈ 0 classes/sec

Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.arrayCopy:·class.unload.norm":
  ≈ 0 classes/op

Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.arrayCopy:·gc.alloc.rate":
  17871.924 ±(99.9%) 85.822 MB/sec [Average]
  (min, avg, max) = (17722.084, 17871.924, 17975.874), stdev = 80.278
  CI (99.9%): [17786.102, 17957.746] (assumes normal distribution)

Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.arrayCopy:·gc.alloc.rate.norm":
  17312.000 ±(99.9%) 0.001 B/op [Average]
  (min, avg, max) = (17312.000, 17312.000, 17312.000), stdev = 0.001
  CI (99.9%): [17312.000, 17312.000] (assumes normal distribution)

Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.arrayCopy:·gc.count":
  1104.000 ±(99.9%) 0.001 counts [Sum]
  (min, avg, max) = (73.000, 73.600, 74.000), stdev = 0.507
  CI (99.9%): [1104.000, 1104.000] (assumes normal distribution)

Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.arrayCopy:·gc.time":
  1738.000 ±(99.9%) 0.001 ms [Sum]
  (min, avg, max) = (112.000, 115.867, 118.000), stdev = 1.807
  CI (99.9%): [1738.000, 1738.000] (assumes normal distribution)

Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.arrayCopy:·perf":
Perf stats:
--------------------------------------------------

             36388      context-switches                 #    663.7 cs/sec  cs_per_second     
              6179      cpu-migrations                   #    112.7 migrations/sec  migrations_per_second
             11112      page-faults                      #    202.7 faults/sec  page_faults_per_second
          54825.21 msec task-clock                       #      1.3 CPUs  CPUs_utilized       
        8174917130      L1-dcache-load-misses            #    133.5 %  l1d_miss_rate            (36.18%)
     <not counted>      L1-icache-load-misses            #      nan %  l1i_miss_rate          
         100229722      LLC-loads                        #      9.1 %  llc_miss_rate            (13.92%)
          69155417      branch-misses                    #      1.0 %  branch_miss_rate         (21.42%)
        6861421737      branches                         #    125.2 M/sec  branch_frequency     (28.66%)
      129541424978      cpu-cycles                       #      2.4 GHz  cycles_frequency       (35.64%)
       39671363508      instructions                     #      0.3 instructions  insn_per_cycle  (42.34%)
        6068450268      dTLB-loads                       #      0.1 %  dtlb_miss_rate           (46.74%)
                        TopdownL1                        #     58.3 %  tma_backend_bound      
                                                         #     36.9 %  tma_bad_speculation      (49.56%)
                                                         #      1.0 %  tma_frontend_bound       (53.43%)
                                                         #      3.8 %  tma_retiring             (60.04%)

      27.353370087 seconds time elapsed

      82.032009000 seconds user
       3.144910000 seconds sys



             37587      context-switches                 #    685.6 cs/sec  cs_per_second     
              6492      cpu-migrations                   #    118.4 migrations/sec  migrations_per_second
             11583      page-faults                      #    211.3 faults/sec  page_faults_per_second
          54821.27 msec task-clock                       #      1.3 CPUs  CPUs_utilized       
        8127559158      L1-dcache-load-misses            #    133.0 %  l1d_miss_rate            (36.41%)
     <not counted>      L1-icache-load-misses            #      nan %  l1i_miss_rate          
          95086492      LLC-loads                        #      8.8 %  llc_miss_rate            (14.03%)
          68424264      branch-misses                    #      1.0 %  branch_miss_rate         (21.05%)
        6819752586      branches                         #    124.4 M/sec  branch_frequency     (27.80%)
      129526770947      cpu-cycles                       #      2.4 GHz  cycles_frequency       (34.70%)
       39453372473      instructions                     #      0.3 instructions  insn_per_cycle  (41.51%)
        6000656972      dTLB-loads                       #      0.1 %  dtlb_miss_rate           (46.68%)
                        TopdownL1                        #     61.3 %  tma_backend_bound      
                                                         #     33.8 %  tma_bad_speculation      (49.86%)
                                                         #      0.9 %  tma_frontend_bound       (53.41%)
                                                         #      3.9 %  tma_retiring             (60.12%)

      27.343454063 seconds time elapsed

      81.977758000 seconds user
       3.129205000 seconds sys



             37716      context-switches                 #    688.5 cs/sec  cs_per_second     
              6599      cpu-migrations                   #    120.5 migrations/sec  migrations_per_second
             11936      page-faults                      #    217.9 faults/sec  page_faults_per_second
          54781.04 msec task-clock                       #      1.3 CPUs  CPUs_utilized       
        8132362763      L1-dcache-load-misses            #    133.8 %  l1d_miss_rate            (36.20%)
     <not counted>      L1-icache-load-misses            #      nan %  l1i_miss_rate          
          96764539      LLC-loads                        #      9.0 %  llc_miss_rate            (14.44%)
          66921214      branch-misses                    #      1.0 %  branch_miss_rate         (21.66%)
        6816579363      branches                         #    124.4 M/sec  branch_frequency     (28.67%)
      128882592483      cpu-cycles                       #      2.4 GHz  cycles_frequency       (35.60%)
       39363578765      instructions                     #      0.3 instructions  insn_per_cycle  (42.97%)
        6012216680      dTLB-loads                       #      0.1 %  dtlb_miss_rate           (46.70%)
                        TopdownL1                        #     62.9 %  tma_backend_bound      
                                                         #     32.0 %  tma_bad_speculation      (49.58%)
                                                         #      1.0 %  tma_frontend_bound       (53.34%)
                                                         #      4.1 %  tma_retiring             (60.01%)

      27.334458124 seconds time elapsed

      81.916734000 seconds user
       3.233539000 seconds sys




# JMH version: 1.36
# VM version: JDK 21.0.13.0.3, OpenJDK 64-Bit Server VM, 21.0.13.0.3+1-alpine-r0
# VM invoker: /usr/lib/jvm/java-21-openjdk/bin/java
# VM options: -Xms2G -Xmx2G -XX:+UseG1GC -XX:+AlwaysPreTouch
# Blackhole mode: compiler (auto-detected, use -Djmh.blackhole.autoDetect=false to disable)
# Warmup: 3 iterations, 5 s each
# Measurement: 5 iterations, 5 s each
# Timeout: 10 min per iteration
# Threads: 2 threads, will synchronize iterations
# Benchmark mode: Throughput, ops/time
# Benchmark: me.andreasmelone.benchmarks.ArrayCopyBenchmark.systemArrayCopy

# Run progress: 0.81% complete, ETA 04:33:13
# Fork: 1 of 3
# Preparing profilers: LinuxPerfProfiler LinuxPerfAsmProfiler 
# Profilers consume stdout and stderr from target VM, use -v EXTRA to copy to console
# Warmup Iteration   1: 1074571.266 ops/s
# Warmup Iteration   2: 1092813.349 ops/s
# Warmup Iteration   3: 1082729.638 ops/s
Iteration   1: 1083813.857 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17884.634 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           74.000 counts
                 ·gc.time:            121.000 ms

Iteration   2: 1079387.237 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17809.485 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           73.000 counts
                 ·gc.time:            118.000 ms

Iteration   3: 1077586.661 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17789.315 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           73.000 counts
                 ·gc.time:            115.000 ms

Iteration   4: 1078644.819 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17806.460 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           73.000 counts
                 ·gc.time:            117.000 ms

Iteration   5: 1083104.500 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17862.871 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           74.000 counts
                 ·gc.time:            116.000 ms

# Processing profiler results: LinuxPerfAsmProfiler LinuxPerfProfiler 

# Run progress: 1.08% complete, ETA 04:32:28
# Fork: 2 of 3
# Preparing profilers: LinuxPerfProfiler LinuxPerfAsmProfiler 
# Profilers consume stdout and stderr from target VM, use -v EXTRA to copy to console
# Warmup Iteration   1: 1094532.636 ops/s
# Warmup Iteration   2: 1091184.099 ops/s
# Warmup Iteration   3: 1090475.543 ops/s
Iteration   1: 1074823.922 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17743.766 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           73.000 counts
                 ·gc.time:            116.000 ms

Iteration   2: 1085349.492 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17896.699 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           73.000 counts
                 ·gc.time:            114.000 ms

Iteration   3: 1070625.943 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17674.229 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           73.000 counts
                 ·gc.time:            115.000 ms

Iteration   4: 1080370.509 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17833.057 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           73.000 counts
                 ·gc.time:            114.000 ms

Iteration   5: 1083698.321 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17890.154 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           74.000 counts
                 ·gc.time:            116.000 ms

# Processing profiler results: LinuxPerfAsmProfiler LinuxPerfProfiler 

# Run progress: 1.34% complete, ETA 04:31:28
# Fork: 3 of 3
# Preparing profilers: LinuxPerfProfiler LinuxPerfAsmProfiler 
# Profilers consume stdout and stderr from target VM, use -v EXTRA to copy to console
# Warmup Iteration   1: 1090290.640 ops/s
# Warmup Iteration   2: 1090090.606 ops/s
# Warmup Iteration   3: 1085727.410 ops/s
Iteration   1: 1081827.523 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17851.879 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           74.000 counts
                 ·gc.time:            118.000 ms

Iteration   2: 1082322.729 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17858.368 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           73.000 counts
                 ·gc.time:            116.000 ms

Iteration   3: 1073872.048 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17727.844 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           73.000 counts
                 ·gc.time:            114.000 ms

Iteration   4: 1063448.171 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17555.702 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           72.000 counts
                 ·gc.time:            115.000 ms

Iteration   5: 1075091.179 ops/s
                 ·class.load:         ≈ 0 classes/sec
                 ·class.load.norm:    ≈ 0 classes/op
                 ·class.unload:       ≈ 0 classes/sec
                 ·class.unload.norm:  ≈ 0 classes/op
                 ·gc.alloc.rate:      17741.304 MB/sec
                 ·gc.alloc.rate.norm: 17312.000 B/op
                 ·gc.count:           73.000 counts
                 ·gc.time:            114.000 ms

# Processing profiler results: LinuxPerfAsmProfiler LinuxPerfProfiler 


Result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.systemArrayCopy":
  1078264.461 ±(99.9%) 6314.838 ops/s [Average]
  (min, avg, max) = (1063448.171, 1078264.461, 1085349.492), stdev = 5906.903
  CI (99.9%): [1071949.623, 1084579.299] (assumes normal distribution)

Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.systemArrayCopy:·asm":
PrintAssembly processed: 49753 total address lines.
Perf output processed (skipped 17.635 seconds):
 Column 1: cycles (21650 events)

Hottest code regions (>10.00% "cycles" events):
 Event counts are percents of total event count.

....[Hottest Region 1]..............................................................................
c2, level 4, me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub, version 5, compile id 642 

                                ; - org.openjdk.jmh.infra.Blackhole::consume@7 (line 315)
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@20 (line 119)
            0x00007f090990b594: 004c 8b5c | 2440 450f | b693 9500 
            0x00007f090990b5a0: ;*getfield isDone {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@30 (line 121)
            0x00007f090990b5a0: 0000 4585 | d20f 8501 | 0200 0041 | ba01 0000 | 004c 8954 | 2418 e921 | 0100 000f 
            0x00007f090990b5bc: ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@33 (line 121)
            0x00007f090990b5bc: 1f44 0000 | 4d89 97b8 | 0100 0041 | 0f0d 8ac0 | 0000 0048 | c700 0100 | 0000 410f | 0d8a 0001 
            0x00007f090990b5dc: ;   {metadata(&apos;java/lang/String&apos;[])}
            0x00007f090990b5dc: 0000 c740 | 0820 ec00 | 0041 0f0d | 8a40 0100 | 00c7 400c | e410 0000 | 410f 0d8a | 8001 0000 
   0.61%    0x00007f090990b5fc: 4889 6c24 | 404c 895c | 2448 4c89 | 0424 4889 
            0x00007f090990b60c: ;*anewarray {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.ArrayCopyBenchmark::systemArrayCopy@3 (line 23)
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@17 (line 119)
            0x00007f090990b60c: 5c24 0848 | 8bf8 4881 | c7d8 2100 | 0048 8bf0 | 4883 c610 | 488b d84c | 8b54 2418 
   0.04%    0x00007f090990b628: ;*ladd {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@26 (line 120)
   0.04%    0x00007f090990b628: 4983 c201 | 4c89 5424 | 18b9 3904 | 0000 c5fd | efc0 e90d | 0000 00c5 | fe7f 07c5 | fe7f 4720 
  24.67%    0x00007f090990b648: 4883 c740 | 4883 e908 | 7ded 4883 | c104 7c0c | c5fe 7f07 | 4883 c720 | 4883 e904 | 4883 c104 
            0x00007f090990b668: 7e17 48c7 | c0ff ffff | ffc4 e2f0 | f5c0 c4e1 | fb92 f862 | f1fe 2f7f | 0748 8b7c | 2408 ba72 
            0x00007f090990b688: 0800 00c5 | f877 49ba | c08f 3609 | 097f 0000 
   0.01%    0x00007f090990b698: ;   {other}
   0.01%    0x00007f090990b698: 41ff d20f | 1f84 0000 
            0x00007f090990b6a0: ;*invokestatic arraycopy {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.ArrayCopyBenchmark::systemArrayCopy@17 (line 24)
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@17 (line 119)
            0x00007f090990b6a0: 0000 004c | 8b54 2448 | 450f b69a 
            0x00007f090990b6ac: ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@33 (line 121)
            0x00007f090990b6ac: 9500 0000 | 4d8b 9758 
            0x00007f090990b6b4: ;   {oop(a &apos;java/lang/String&apos;[2162] {0x0000000080002850})}
            0x00007f090990b6b4: 0400 0049 | b850 2800 | 8000 0000 
            0x00007f090990b6c0: ; ImmutableOopMap {r8=Oop [8]=Derived_oop_r8 [0]=Oop [64]=Oop [72]=Oop [80]=Oop }
                                ;*ifeq {reexecute=1 rethrow=0 return_oop=0}
                                ; - (reexecute) me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@33 (line 121)
                                ;   {poll}
            0x00007f090990b6c0: 0041 8502 | 4585 db75 | 7448 8b6c | 2440 4c8b | 5c24 484c | 8b04 2448 | 8b5c 2408 | 498b 87b8 
            0x00007f090990b6e0: 0100 004c | 8bd0 4981 | c2a0 4300 
            0x00007f090990b6ec: ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@33 (line 121)
            0x00007f090990b6ec: 004d 3b97 | c801 0000 | 0f82 c6fe | ffff 4889 | 5c24 084c | 8904 244c | 895c 2448 | 4889 6c24 
            0x00007f090990b70c: ;   {metadata(&apos;java/lang/String&apos;[])}
            0x00007f090990b70c: 4048 be20 | ec00 b908 | 7f00 00ba | e410 0000 
            0x00007f090990b71c: ;   {oop(a &apos;java/lang/String&apos;[2162] {0x0000000080002850})}
            0x00007f090990b71c: 48bd 5028 | 0080 0000 | 0000 6690 
            0x00007f090990b728: ;   {runtime_call _new_array_Java}
            0x00007f090990b728: c5f8 77e8 
            0x00007f090990b72c: ; ImmutableOopMap {rbp=Oop [8]=Derived_oop_rbp [0]=Oop [64]=Oop [72]=Oop [80]=Oop }
                                ;*anewarray {reexecute=0 rethrow=0 return_oop=1}
                                ; - me.andreasmelone.benchmarks.ArrayCopyBenchmark::systemArrayCopy@3 (line 23)
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@17 (line 119)
            0x00007f090990b72c: d081 b6ff 
            0x00007f090990b730: ;   {other}
            0x00007f090990b730: 0f1f 8400 
....................................................................................................
  58.18%  <total for region 1>

....[Hottest Region 2]..............................................................................
runtime stub, StubRoutines::jint_disjoint_arraycopy_avx3 

            0x00007f09093691e0: 498b c349 | b8ff ffff | ffff ffff | ffc4 42f8 | f5c0 c4c1 | fb92 d062 | f17e aa6f | 0c8f 62f1 
            0x00007f0909369200: 7e2a 7f0c | 8e49 8bcb | 4c8b c24d | 2bc3 4983 | f830 0f8c | b9fd ffff | 4983 e830 | 0f1f 4000 
            0x00007f0909369220: c5fe 6f0c | 8fc5 fe7f | 0c8e c5fe | 6f4c 8f20 | c5fe 7f4c | 8e20 c5fe | 6f4c 8f40 | c5fe 7f4c 
            0x00007f0909369240: 8e40 c5fe | 6f4c 8f60 | c5fe 7f4c | 8e60 c5fe | 6f8c 8f80 | 0000 00c5 | fe7f 8c8e | 8000 0000 
            0x00007f0909369260: c5fe 6f8c | 8fa0 0000 | 00c5 fe7f | 8c8e a000 | 0000 4883 | c130 4983 | e830 7fa4 | 4983 c030 
            0x00007f0909369280: e94c fdff | ff4d 8bd8 | 488b c648 | 8bf7 488b | f84c 8bc6 | 488b c749 | d1eb 498b | cbf3 48a5 
            0x00007f09093692a0: 49c1 e303 | 49c1 eb02 | 488b f049 | 8bf8 498b | cb4c 8bc2 | 4d2b c3e9 | 15fd ffff | 4c8b de49 
            0x00007f09093692c0: 83e3 3f0f | 8443 0000 | 0049 f7db | 4983 c340 | 49c1 eb02 | 498b c349 | b8ff ffff | ffff ffff 
            0x00007f09093692e0: ffc4 42f8 | f5c0 c4c1 | fb92 d062 | f17e ca6f | 0c8f 62f1 | 7e4a 7f0c | 8e49 8bcb | 4c8b c24d 
            0x00007f0909369300: 2bc3 4983 | f830 0f8c | 5600 0000 | 4983 e830 | 6666 660f | 1f84 0000 | 0000 0066 | 6666 9090 
   1.18%    0x00007f0909369320: 62f1 fe48 | 6f0c 8f62 | f1fe 487f | 0c8e 62f1 | fe48 6f4c | 8f01 62f1 | fe48 7f4c | 8e01 62f1 
            0x00007f0909369340: fe48 6f4c | 8f02 62f1 | fe48 7f4c | 8e02 4883 | c130 4983 | e830 7fc8 | 4983 c030 | 0f8e a001 
            0x00007f0909369360: 0000 4983 | f808 7f27 | 48b8 ffff | ffff ffff | ffff c4e2 | b8f5 c0c4 | e1fb 92d0 | 62f1 7eaa 
            0x00007f0909369380: 6f0c 8f62 | f17e 2a7f | 0c8e e973 | 0100 0049 | 83f8 107f | 2748 b8ff | ffff ffff | ffff ffc4 
            0x00007f09093693a0: e2b8 f5c0 | c4e1 fb92 | d062 f17e | ca6f 0c8f | 62f1 7e4a | 7f0c 8ee9 | 4601 0000 | 4983 f818 
   0.01%    0x00007f09093693c0: 7f3b 62f1 | fe48 6f0c | 8f62 f1fe | 487f 0c8e | 4983 e810 | 48b8 ffff | ffff ffff | ffff c4e2 
            0x00007f09093693e0: b8f5 c0c4 | e1fb 92d0 | 62f1 7eaa | 6f4c 8f02 | 62f1 7e2a | 7f4c 8e02 | e905 0100 | 0049 83f8 
            0x00007f0909369400: 207f 4762 | f1fe 486f | 0c8f 62f1 | fe48 7f0c | 8ec5 fe6f | 4c8f 40c5 | fe7f 4c8e | 4049 83e8 
            0x00007f0909369420: 1848 b8ff | ffff ffff | ffff ffc4 | e2b8 f5c0 | c4e1 fb92 | d062 f17e | aa6f 4c8f | 0362 f17e 
            0x00007f0909369440: 2a7f 4c8e | 03e9 b800 | 0000 4983 | f828 7f4b | 62f1 fe48 | 6f0c 8f62 | f1fe 487f | 0c8e 62f1 
            0x00007f0909369460: fe48 6f4c | 8f01 62f1 | fe48 7f4c | 8e01 4983 | e820 48b8 | ffff ffff | ffff ffff | c4e2 b8f5 
            0x00007f0909369480: c0c4 e1fb | 92d0 62f1 | 7eaa 6f4c | 8f04 62f1 | 7e2a 7f4c | 8e04 e967 | 0000 0049 | 83f8 300f 
            0x00007f09093694a0: 8f16 fdff | ff62 f1fe | 486f 0c8f | 62f1 fe48 | 7f0c 8e62 | f1fe 486f | 4c8f 0162 | f1fe 487f 
            0x00007f09093694c0: 4c8e 01c5 | fe6f 8c8f | 8000 0000 | c5fe 7f8c | 8e80 0000 | 0049 83e8 | 2848 b8ff | ffff ffff 
....................................................................................................
  29.64%  <total for region 2>

....[Hottest Regions]...............................................................................
  58.18%          c2, level 4  me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub, version 5, compile id 642 
  29.64%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   1.48%  ld-musl-x86_64.so.1  memset 
   0.88%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   0.77%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   0.52%            libjvm.so  [unknown] 
   0.36%            libjvm.so  [unknown] 
   0.35%            libjvm.so  [unknown] 
   0.35%            libjvm.so  [unknown] 
   0.34%            libjvm.so  [unknown] 
   0.32%            libjvm.so  [unknown] 
   0.20%            libjvm.so  [unknown] 
   0.19%            libjvm.so  [unknown] 
   0.17%            libjvm.so  [unknown] 
   0.17%            libjvm.so  [unknown] 
   0.16%                       <unknown> 
   0.14%            libjvm.so  [unknown] 
   0.12%            libjvm.so  [unknown] 
   0.11%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   0.11%            libjvm.so  [unknown] 
   5.45%  <...other 507 warm regions...>
....................................................................................................
 100.00%  <totals>

....[Hottest Methods (after inlining)]..............................................................
  58.18%          c2, level 4  me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub, version 5, compile id 642 
  31.53%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   5.28%            libjvm.so  [unknown] 
   1.52%                       <unknown> 
   1.49%  ld-musl-x86_64.so.1  memset 
   0.08%  ld-musl-x86_64.so.1  sem_timedwait 
   0.08%  ld-musl-x86_64.so.1  pthread_mutex_unlock 
   0.07%  ld-musl-x86_64.so.1  __tls_get_addr 
   0.06%  ld-musl-x86_64.so.1  pthread_mutex_lock 
   0.06%    [kernel.kallsyms]  asm_sysvec_apic_timer_interrupt 
   0.05%               [vdso]  __vdso_clock_gettime 
   0.05%    [kernel.kallsyms]  queued_spin_lock_slowpath 
   0.05%    [kernel.kallsyms]  clear_bhb_loop 
   0.05%    [kernel.kallsyms]  native_write_msr 
   0.04%    [kernel.kallsyms]  do_syscall_64 
   0.04%    [kernel.kallsyms]  entry_SYSCALL_64 
   0.04%  ld-musl-x86_64.so.1  [unknown] 
   0.04%  ld-musl-x86_64.so.1  pthread_mutex_timedlock 
   0.03%    [kernel.kallsyms]  _raw_spin_lock 
   0.03%    [kernel.kallsyms]  run_posix_cpu_timers 
   1.23%  <...other 163 warm methods...>
....................................................................................................
 100.00%  <totals>

....[Distribution by Source]........................................................................
  58.18%          c2, level 4
  31.53%         runtime stub
   5.28%            libjvm.so
   1.95%  ld-musl-x86_64.so.1
   1.52%                     
   1.42%    [kernel.kallsyms]
   0.05%               [vdso]
   0.05%          interpreter
   0.00%          c1, level 3
   0.00%                [kvm]
....................................................................................................
 100.00%  <totals>

PrintAssembly processed: 48061 total address lines.
Perf output processed (skipped 17.499 seconds):
 Column 1: cycles (22372 events)

Hottest code regions (>10.00% "cycles" events):
 Event counts are percents of total event count.

....[Hottest Region 1]..............................................................................
c2, level 4, me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub, version 5, compile id 630 

                                ; - org.openjdk.jmh.infra.Blackhole::consume@7 (line 315)
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@20 (line 119)
            0x00007f6f9fb0a914: 004c 8b5c | 2440 450f | b693 9500 
            0x00007f6f9fb0a920: ;*getfield isDone {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@30 (line 121)
            0x00007f6f9fb0a920: 0000 4585 | d20f 8501 | 0200 0041 | ba01 0000 | 004c 8954 | 2418 e921 | 0100 000f 
            0x00007f6f9fb0a93c: ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@33 (line 121)
            0x00007f6f9fb0a93c: 1f44 0000 | 4d89 97b8 | 0100 0041 | 0f0d 8ac0 | 0000 0048 | c700 0100 | 0000 410f | 0d8a 0001 
            0x00007f6f9fb0a95c: ;   {metadata(&apos;java/lang/String&apos;[])}
            0x00007f6f9fb0a95c: 0000 c740 | 0820 ec00 | 0041 0f0d | 8a40 0100 | 00c7 400c | e410 0000 | 410f 0d8a | 8001 0000 
   0.48%    0x00007f6f9fb0a97c: 4889 6c24 | 404c 895c | 2448 4c89 | 0424 4889 
            0x00007f6f9fb0a98c: ;*anewarray {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.ArrayCopyBenchmark::systemArrayCopy@3 (line 23)
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@17 (line 119)
            0x00007f6f9fb0a98c: 5c24 0848 | 8bf8 4881 | c7d8 2100 | 0048 8bf0 | 4883 c610 | 488b d84c | 8b54 2418 
   0.04%    0x00007f6f9fb0a9a8: ;*ladd {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@26 (line 120)
   0.04%    0x00007f6f9fb0a9a8: 4983 c201 | 4c89 5424 | 18b9 3904 | 0000 c5fd | efc0 e90d | 0000 00c5 | fe7f 07c5 | fe7f 4720 
  23.68%    0x00007f6f9fb0a9c8: 4883 c740 | 4883 e908 | 7ded 4883 | c104 7c0c | c5fe 7f07 | 4883 c720 | 4883 e904 | 4883 c104 
            0x00007f6f9fb0a9e8: 7e17 48c7 | c0ff ffff | ffc4 e2f0 | f5c0 c4e1 | fb92 f862 | f1fe 2f7f | 0748 8b7c | 2408 ba72 
            0x00007f6f9fb0aa08: 0800 00c5 | f877 49ba | c08f 569f | 6f7f 0000 
   0.00%    0x00007f6f9fb0aa18: ;   {other}
   0.00%    0x00007f6f9fb0aa18: 41ff d20f | 1f84 0000 
            0x00007f6f9fb0aa20: ;*invokestatic arraycopy {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.ArrayCopyBenchmark::systemArrayCopy@17 (line 24)
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@17 (line 119)
            0x00007f6f9fb0aa20: 0000 004c | 8b54 2448 | 450f b69a 
            0x00007f6f9fb0aa2c: ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@33 (line 121)
            0x00007f6f9fb0aa2c: 9500 0000 | 4d8b 9758 
            0x00007f6f9fb0aa34: ;   {oop(a &apos;java/lang/String&apos;[2162] {0x0000000080003060})}
            0x00007f6f9fb0aa34: 0400 0049 | b860 3000 | 8000 0000 
            0x00007f6f9fb0aa40: ; ImmutableOopMap {r8=Oop [8]=Derived_oop_r8 [0]=Oop [64]=Oop [72]=Oop [80]=Oop }
                                ;*ifeq {reexecute=1 rethrow=0 return_oop=0}
                                ; - (reexecute) me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@33 (line 121)
                                ;   {poll}
            0x00007f6f9fb0aa40: 0041 8502 | 4585 db75 | 7448 8b6c | 2440 4c8b | 5c24 484c | 8b04 2448 | 8b5c 2408 | 498b 87b8 
            0x00007f6f9fb0aa60: 0100 004c | 8bd0 4981 | c2a0 4300 
            0x00007f6f9fb0aa6c: ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@33 (line 121)
            0x00007f6f9fb0aa6c: 004d 3b97 | c801 0000 | 0f82 c6fe | ffff 4889 | 5c24 084c | 8904 244c | 895c 2448 | 4889 6c24 
            0x00007f6f9fb0aa8c: ;   {metadata(&apos;java/lang/String&apos;[])}
            0x00007f6f9fb0aa8c: 4048 be20 | ec00 506f | 7f00 00ba | e410 0000 
            0x00007f6f9fb0aa9c: ;   {oop(a &apos;java/lang/String&apos;[2162] {0x0000000080003060})}
            0x00007f6f9fb0aa9c: 48bd 6030 | 0080 0000 | 0000 6690 
            0x00007f6f9fb0aaa8: ;   {runtime_call _new_array_Java}
            0x00007f6f9fb0aaa8: c5f8 77e8 
            0x00007f6f9fb0aaac: ; ImmutableOopMap {rbp=Oop [8]=Derived_oop_rbp [0]=Oop [64]=Oop [72]=Oop [80]=Oop }
                                ;*anewarray {reexecute=0 rethrow=0 return_oop=1}
                                ; - me.andreasmelone.benchmarks.ArrayCopyBenchmark::systemArrayCopy@3 (line 23)
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@17 (line 119)
            0x00007f6f9fb0aaac: 508e b6ff 
....................................................................................................
  55.65%  <total for region 1>

....[Hottest Region 2]..............................................................................
runtime stub, StubRoutines::jint_disjoint_arraycopy_avx3 

            0x00007f6f9f5691e0: 498b c349 | b8ff ffff | ffff ffff | ffc4 42f8 | f5c0 c4c1 | fb92 d062 | f17e aa6f | 0c8f 62f1 
            0x00007f6f9f569200: 7e2a 7f0c | 8e49 8bcb | 4c8b c24d | 2bc3 4983 | f830 0f8c | b9fd ffff | 4983 e830 | 0f1f 4000 
            0x00007f6f9f569220: c5fe 6f0c | 8fc5 fe7f | 0c8e c5fe | 6f4c 8f20 | c5fe 7f4c | 8e20 c5fe | 6f4c 8f40 | c5fe 7f4c 
            0x00007f6f9f569240: 8e40 c5fe | 6f4c 8f60 | c5fe 7f4c | 8e60 c5fe | 6f8c 8f80 | 0000 00c5 | fe7f 8c8e | 8000 0000 
            0x00007f6f9f569260: c5fe 6f8c | 8fa0 0000 | 00c5 fe7f | 8c8e a000 | 0000 4883 | c130 4983 | e830 7fa4 | 4983 c030 
            0x00007f6f9f569280: e94c fdff | ff4d 8bd8 | 488b c648 | 8bf7 488b | f84c 8bc6 | 488b c749 | d1eb 498b | cbf3 48a5 
            0x00007f6f9f5692a0: 49c1 e303 | 49c1 eb02 | 488b f049 | 8bf8 498b | cb4c 8bc2 | 4d2b c3e9 | 15fd ffff | 4c8b de49 
            0x00007f6f9f5692c0: 83e3 3f0f | 8443 0000 | 0049 f7db | 4983 c340 | 49c1 eb02 | 498b c349 | b8ff ffff | ffff ffff 
            0x00007f6f9f5692e0: ffc4 42f8 | f5c0 c4c1 | fb92 d062 | f17e ca6f | 0c8f 62f1 | 7e4a 7f0c | 8e49 8bcb | 4c8b c24d 
            0x00007f6f9f569300: 2bc3 4983 | f830 0f8c | 5600 0000 | 4983 e830 | 6666 660f | 1f84 0000 | 0000 0066 | 6666 9090 
   2.49%    0x00007f6f9f569320: 62f1 fe48 | 6f0c 8f62 | f1fe 487f | 0c8e 62f1 | fe48 6f4c | 8f01 62f1 | fe48 7f4c | 8e01 62f1 
            0x00007f6f9f569340: fe48 6f4c | 8f02 62f1 | fe48 7f4c | 8e02 4883 | c130 4983 | e830 7fc8 | 4983 c030 | 0f8e a001 
            0x00007f6f9f569360: 0000 4983 | f808 7f27 | 48b8 ffff | ffff ffff | ffff c4e2 | b8f5 c0c4 | e1fb 92d0 | 62f1 7eaa 
            0x00007f6f9f569380: 6f0c 8f62 | f17e 2a7f | 0c8e e973 | 0100 0049 | 83f8 107f | 2748 b8ff | ffff ffff | ffff ffc4 
            0x00007f6f9f5693a0: e2b8 f5c0 | c4e1 fb92 | d062 f17e | ca6f 0c8f | 62f1 7e4a | 7f0c 8ee9 | 4601 0000 | 4983 f818 
   0.00%    0x00007f6f9f5693c0: 7f3b 62f1 | fe48 6f0c | 8f62 f1fe | 487f 0c8e | 4983 e810 | 48b8 ffff | ffff ffff | ffff c4e2 
            0x00007f6f9f5693e0: b8f5 c0c4 | e1fb 92d0 | 62f1 7eaa | 6f4c 8f02 | 62f1 7e2a | 7f4c 8e02 | e905 0100 | 0049 83f8 
            0x00007f6f9f569400: 207f 4762 | f1fe 486f | 0c8f 62f1 | fe48 7f0c | 8ec5 fe6f | 4c8f 40c5 | fe7f 4c8e | 4049 83e8 
            0x00007f6f9f569420: 1848 b8ff | ffff ffff | ffff ffc4 | e2b8 f5c0 | c4e1 fb92 | d062 f17e | aa6f 4c8f | 0362 f17e 
            0x00007f6f9f569440: 2a7f 4c8e | 03e9 b800 | 0000 4983 | f828 7f4b | 62f1 fe48 | 6f0c 8f62 | f1fe 487f | 0c8e 62f1 
            0x00007f6f9f569460: fe48 6f4c | 8f01 62f1 | fe48 7f4c | 8e01 4983 | e820 48b8 | ffff ffff | ffff ffff | c4e2 b8f5 
            0x00007f6f9f569480: c0c4 e1fb | 92d0 62f1 | 7eaa 6f4c | 8f04 62f1 | 7e2a 7f4c | 8e04 e967 | 0000 0049 | 83f8 300f 
            0x00007f6f9f5694a0: 8f16 fdff | ff62 f1fe | 486f 0c8f | 62f1 fe48 | 7f0c 8e62 | f1fe 486f | 4c8f 0162 | f1fe 487f 
            0x00007f6f9f5694c0: 4c8e 01c5 | fe6f 8c8f | 8000 0000 | c5fe 7f8c | 8e80 0000 | 0049 83e8 | 2848 b8ff | ffff ffff 
....................................................................................................
  32.78%  <total for region 2>

....[Hottest Regions]...............................................................................
  55.65%          c2, level 4  me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub, version 5, compile id 630 
  32.78%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   1.61%  ld-musl-x86_64.so.1  memset 
   0.79%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   0.67%            libjvm.so  [unknown] 
   0.57%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   0.41%            libjvm.so  [unknown] 
   0.38%            libjvm.so  [unknown] 
   0.32%            libjvm.so  [unknown] 
   0.23%            libjvm.so  [unknown] 
   0.19%            libjvm.so  [unknown] 
   0.17%            libjvm.so  [unknown] 
   0.15%            libjvm.so  [unknown] 
   0.11%            libjvm.so  [unknown] 
   0.10%            libjvm.so  [unknown] 
   0.09%            libjvm.so  [unknown] 
   0.09%            libjvm.so  [unknown] 
   0.09%            libjvm.so  [unknown] 
   0.08%            libjvm.so  [unknown] 
   0.08%            libjvm.so  [unknown] 
   5.42%  <...other 538 warm regions...>
....................................................................................................
 100.00%  <totals>

....[Hottest Methods (after inlining)]..............................................................
  55.65%          c2, level 4  me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub, version 5, compile id 630 
  34.37%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   5.90%            libjvm.so  [unknown] 
   1.62%  ld-musl-x86_64.so.1  memset 
   0.33%                       <unknown> 
   0.08%    [kernel.kallsyms]  clear_bhb_loop 
   0.08%               [vdso]  __vdso_clock_gettime 
   0.08%  ld-musl-x86_64.so.1  sem_timedwait 
   0.07%    [kernel.kallsyms]  do_syscall_64 
   0.07%    [kernel.kallsyms]  native_write_msr 
   0.07%  ld-musl-x86_64.so.1  pthread_mutex_lock 
   0.07%    [kernel.kallsyms]  asm_sysvec_apic_timer_interrupt 
   0.06%  ld-musl-x86_64.so.1  __tls_get_addr 
   0.06%  ld-musl-x86_64.so.1  pthread_mutex_timedlock 
   0.05%  ld-musl-x86_64.so.1  [unknown] 
   0.05%  ld-musl-x86_64.so.1  pthread_mutex_unlock 
   0.04%    [kernel.kallsyms]  perf_adjust_freq_unthr_context 
   0.03%  ld-musl-x86_64.so.1  memcpy 
   0.03%    [kernel.kallsyms]  syscall_return_via_sysret 
   0.03%    [kernel.kallsyms]  sync_regs 
   1.27%  <...other 178 warm methods...>
....................................................................................................
 100.00%  <totals>

....[Distribution by Source]........................................................................
  55.65%          c2, level 4
  34.37%         runtime stub
   5.90%            libjvm.so
   2.10%  ld-musl-x86_64.so.1
   1.52%    [kernel.kallsyms]
   0.33%                     
   0.08%               [vdso]
   0.04%          interpreter
   0.00%          c1, level 3
   0.00%                [kvm]
   0.00%     Unknown, level 0
....................................................................................................
 100.00%  <totals>

PrintAssembly processed: 49427 total address lines.
Perf output processed (skipped 17.590 seconds):
 Column 1: cycles (22929 events)

Hottest code regions (>10.00% "cycles" events):
 Event counts are percents of total event count.

....[Hottest Region 1]..............................................................................
c2, level 4, me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub, version 5, compile id 635 

                                ; - org.openjdk.jmh.infra.Blackhole::consume@7 (line 315)
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@20 (line 119)
            0x00007f89dd70aa94: 004c 8b5c | 2440 450f | b693 9500 
            0x00007f89dd70aaa0: ;*getfield isDone {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@30 (line 121)
            0x00007f89dd70aaa0: 0000 4585 | d20f 8501 | 0200 0041 | ba01 0000 | 004c 8954 | 2418 e921 | 0100 000f 
            0x00007f89dd70aabc: ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@33 (line 121)
            0x00007f89dd70aabc: 1f44 0000 | 4d89 97b8 | 0100 0041 | 0f0d 8ac0 | 0000 0048 | c700 0100 | 0000 410f | 0d8a 0001 
            0x00007f89dd70aadc: ;   {metadata(&apos;java/lang/String&apos;[])}
            0x00007f89dd70aadc: 0000 c740 | 0820 ec00 | 0041 0f0d | 8a40 0100 | 00c7 400c | e410 0000 | 410f 0d8a | 8001 0000 
   0.27%    0x00007f89dd70aafc: 4889 6c24 | 404c 895c | 2448 4c89 | 0424 4889 
            0x00007f89dd70ab0c: ;*anewarray {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.ArrayCopyBenchmark::systemArrayCopy@3 (line 23)
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@17 (line 119)
            0x00007f89dd70ab0c: 5c24 0848 | 8bf8 4881 | c7d8 2100 | 0048 8bf0 | 4883 c610 | 488b d84c | 8b54 2418 
            0x00007f89dd70ab28: ;*ladd {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@26 (line 120)
            0x00007f89dd70ab28: 4983 c201 | 4c89 5424 | 18b9 3904 | 0000 c5fd | efc0 e90d | 0000 00c5 | fe7f 07c5 | fe7f 4720 
  22.23%    0x00007f89dd70ab48: 4883 c740 | 4883 e908 | 7ded 4883 | c104 7c0c | c5fe 7f07 | 4883 c720 | 4883 e904 | 4883 c104 
            0x00007f89dd70ab68: 7e17 48c7 | c0ff ffff | ffc4 e2f0 | f5c0 c4e1 | fb92 f862 | f1fe 2f7f | 0748 8b7c | 2408 ba72 
            0x00007f89dd70ab88: 0800 00c5 | f877 49ba | c08f 16dd | 897f 0000 
   0.02%    0x00007f89dd70ab98: ;   {other}
   0.02%    0x00007f89dd70ab98: 41ff d20f | 1f84 0000 
            0x00007f89dd70aba0: ;*invokestatic arraycopy {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.ArrayCopyBenchmark::systemArrayCopy@17 (line 24)
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@17 (line 119)
            0x00007f89dd70aba0: 0000 004c | 8b54 2448 | 450f b69a 
            0x00007f89dd70abac: ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@33 (line 121)
            0x00007f89dd70abac: 9500 0000 | 4d8b 9758 
            0x00007f89dd70abb4: ;   {oop(a &apos;java/lang/String&apos;[2162] {0x000000008004ce90})}
            0x00007f89dd70abb4: 0400 0049 | b890 ce04 | 8000 0000 
            0x00007f89dd70abc0: ; ImmutableOopMap {r8=Oop [8]=Derived_oop_r8 [0]=Oop [64]=Oop [72]=Oop [80]=Oop }
                                ;*ifeq {reexecute=1 rethrow=0 return_oop=0}
                                ; - (reexecute) me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@33 (line 121)
                                ;   {poll}
            0x00007f89dd70abc0: 0041 8502 | 4585 db75 | 7448 8b6c | 2440 4c8b | 5c24 484c | 8b04 2448 | 8b5c 2408 | 498b 87b8 
            0x00007f89dd70abe0: 0100 004c | 8bd0 4981 | c2a0 4300 
            0x00007f89dd70abec: ;*ifeq {reexecute=0 rethrow=0 return_oop=0}
                                ; - me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub@33 (line 121)
            0x00007f89dd70abec: 004d 3b97 | c801 0000 | 0f82 c6fe | ffff 4889 | 5c24 084c | 8904 244c | 895c 2448 | 4889 6c24 
            0x00007f89dd70ac0c: ;   {metadata(&apos;java/lang/String&apos;[])}
            0x00007f89dd70ac0c: 4048 be20 | ec00 8d89 | 7f00 00ba | e410 0000 
            0x00007f89dd70ac1c: ;   {oop(a &apos;java/lang/String&apos;[2162] {0x000000008004ce90})}
            0x00007f89dd70ac1c: 48bd 90ce | 0480 0000 | 0000 6690 
            0x00007f89dd70ac28: ;   {runtime_call _new_array_Java}
            0x00007f89dd70ac28: c5f8 77e8 
            0x00007f89dd70ac2c: ; ImmutableOopMap {rbp=Oop [8]=Derived_oop_rbp [0]=Oop [64]=Oop [72]=Oop [80]=Oop }
                                ;*anewarray {reexecute=0 rethrow=0 return_oop=1}
....................................................................................................
  50.83%  <total for region 1>

....[Hottest Region 2]..............................................................................
runtime stub, StubRoutines::jint_disjoint_arraycopy_avx3 

            0x00007f89dd1691e0: 498b c349 | b8ff ffff | ffff ffff | ffc4 42f8 | f5c0 c4c1 | fb92 d062 | f17e aa6f | 0c8f 62f1 
            0x00007f89dd169200: 7e2a 7f0c | 8e49 8bcb | 4c8b c24d | 2bc3 4983 | f830 0f8c | b9fd ffff | 4983 e830 | 0f1f 4000 
            0x00007f89dd169220: c5fe 6f0c | 8fc5 fe7f | 0c8e c5fe | 6f4c 8f20 | c5fe 7f4c | 8e20 c5fe | 6f4c 8f40 | c5fe 7f4c 
            0x00007f89dd169240: 8e40 c5fe | 6f4c 8f60 | c5fe 7f4c | 8e60 c5fe | 6f8c 8f80 | 0000 00c5 | fe7f 8c8e | 8000 0000 
            0x00007f89dd169260: c5fe 6f8c | 8fa0 0000 | 00c5 fe7f | 8c8e a000 | 0000 4883 | c130 4983 | e830 7fa4 | 4983 c030 
            0x00007f89dd169280: e94c fdff | ff4d 8bd8 | 488b c648 | 8bf7 488b | f84c 8bc6 | 488b c749 | d1eb 498b | cbf3 48a5 
            0x00007f89dd1692a0: 49c1 e303 | 49c1 eb02 | 488b f049 | 8bf8 498b | cb4c 8bc2 | 4d2b c3e9 | 15fd ffff | 4c8b de49 
            0x00007f89dd1692c0: 83e3 3f0f | 8443 0000 | 0049 f7db | 4983 c340 | 49c1 eb02 | 498b c349 | b8ff ffff | ffff ffff 
            0x00007f89dd1692e0: ffc4 42f8 | f5c0 c4c1 | fb92 d062 | f17e ca6f | 0c8f 62f1 | 7e4a 7f0c | 8e49 8bcb | 4c8b c24d 
            0x00007f89dd169300: 2bc3 4983 | f830 0f8c | 5600 0000 | 4983 e830 | 6666 660f | 1f84 0000 | 0000 0066 | 6666 9090 
   1.57%    0x00007f89dd169320: 62f1 fe48 | 6f0c 8f62 | f1fe 487f | 0c8e 62f1 | fe48 6f4c | 8f01 62f1 | fe48 7f4c | 8e01 62f1 
            0x00007f89dd169340: fe48 6f4c | 8f02 62f1 | fe48 7f4c | 8e02 4883 | c130 4983 | e830 7fc8 | 4983 c030 | 0f8e a001 
            0x00007f89dd169360: 0000 4983 | f808 7f27 | 48b8 ffff | ffff ffff | ffff c4e2 | b8f5 c0c4 | e1fb 92d0 | 62f1 7eaa 
            0x00007f89dd169380: 6f0c 8f62 | f17e 2a7f | 0c8e e973 | 0100 0049 | 83f8 107f | 2748 b8ff | ffff ffff | ffff ffc4 
            0x00007f89dd1693a0: e2b8 f5c0 | c4e1 fb92 | d062 f17e | ca6f 0c8f | 62f1 7e4a | 7f0c 8ee9 | 4601 0000 | 4983 f818 
   0.01%    0x00007f89dd1693c0: 7f3b 62f1 | fe48 6f0c | 8f62 f1fe | 487f 0c8e | 4983 e810 | 48b8 ffff | ffff ffff | ffff c4e2 
            0x00007f89dd1693e0: b8f5 c0c4 | e1fb 92d0 | 62f1 7eaa | 6f4c 8f02 | 62f1 7e2a | 7f4c 8e02 | e905 0100 | 0049 83f8 
            0x00007f89dd169400: 207f 4762 | f1fe 486f | 0c8f 62f1 | fe48 7f0c | 8ec5 fe6f | 4c8f 40c5 | fe7f 4c8e | 4049 83e8 
            0x00007f89dd169420: 1848 b8ff | ffff ffff | ffff ffc4 | e2b8 f5c0 | c4e1 fb92 | d062 f17e | aa6f 4c8f | 0362 f17e 
            0x00007f89dd169440: 2a7f 4c8e | 03e9 b800 | 0000 4983 | f828 7f4b | 62f1 fe48 | 6f0c 8f62 | f1fe 487f | 0c8e 62f1 
            0x00007f89dd169460: fe48 6f4c | 8f01 62f1 | fe48 7f4c | 8e01 4983 | e820 48b8 | ffff ffff | ffff ffff | c4e2 b8f5 
            0x00007f89dd169480: c0c4 e1fb | 92d0 62f1 | 7eaa 6f4c | 8f04 62f1 | 7e2a 7f4c | 8e04 e967 | 0000 0049 | 83f8 300f 
            0x00007f89dd1694a0: 8f16 fdff | ff62 f1fe | 486f 0c8f | 62f1 fe48 | 7f0c 8e62 | f1fe 486f | 4c8f 0162 | f1fe 487f 
            0x00007f89dd1694c0: 4c8e 01c5 | fe6f 8c8f | 8000 0000 | c5fe 7f8c | 8e80 0000 | 0049 83e8 | 2848 b8ff | ffff ffff 
....................................................................................................
  27.80%  <total for region 2>

....[Hottest Region 3]..............................................................................
runtime stub, StubRoutines::jint_disjoint_arraycopy_avx3 

   1.57%    0x00007f89dd169320: 62f1 fe48 | 6f0c 8f62 | f1fe 487f | 0c8e 62f1 | fe48 6f4c | 8f01 62f1 | fe48 7f4c | 8e01 62f1 
            0x00007f89dd169340: fe48 6f4c | 8f02 62f1 | fe48 7f4c | 8e02 4883 | c130 4983 | e830 7fc8 | 4983 c030 | 0f8e a001 
            0x00007f89dd169360: 0000 4983 | f808 7f27 | 48b8 ffff | ffff ffff | ffff c4e2 | b8f5 c0c4 | e1fb 92d0 | 62f1 7eaa 
            0x00007f89dd169380: 6f0c 8f62 | f17e 2a7f | 0c8e e973 | 0100 0049 | 83f8 107f | 2748 b8ff | ffff ffff | ffff ffc4 
            0x00007f89dd1693a0: e2b8 f5c0 | c4e1 fb92 | d062 f17e | ca6f 0c8f | 62f1 7e4a | 7f0c 8ee9 | 4601 0000 | 4983 f818 
   0.01%    0x00007f89dd1693c0: 7f3b 62f1 | fe48 6f0c | 8f62 f1fe | 487f 0c8e | 4983 e810 | 48b8 ffff | ffff ffff | ffff c4e2 
            0x00007f89dd1693e0: b8f5 c0c4 | e1fb 92d0 | 62f1 7eaa | 6f4c 8f02 | 62f1 7e2a | 7f4c 8e02 | e905 0100 | 0049 83f8 
            0x00007f89dd169400: 207f 4762 | f1fe 486f | 0c8f 62f1 | fe48 7f0c | 8ec5 fe6f | 4c8f 40c5 | fe7f 4c8e | 4049 83e8 
            0x00007f89dd169420: 1848 b8ff | ffff ffff | ffff ffc4 | e2b8 f5c0 | c4e1 fb92 | d062 f17e | aa6f 4c8f | 0362 f17e 
            0x00007f89dd169440: 2a7f 4c8e | 03e9 b800 | 0000 4983 | f828 7f4b | 62f1 fe48 | 6f0c 8f62 | f1fe 487f | 0c8e 62f1 
            0x00007f89dd169460: fe48 6f4c | 8f01 62f1 | fe48 7f4c | 8e01 4983 | e820 48b8 | ffff ffff | ffff ffff | c4e2 b8f5 
            0x00007f89dd169480: c0c4 e1fb | 92d0 62f1 | 7eaa 6f4c | 8f04 62f1 | 7e2a 7f4c | 8e04 e967 | 0000 0049 | 83f8 300f 
            0x00007f89dd1694a0: 8f16 fdff | ff62 f1fe | 486f 0c8f | 62f1 fe48 | 7f0c 8e62 | f1fe 486f | 4c8f 0162 | f1fe 487f 
            0x00007f89dd1694c0: 4c8e 01c5 | fe6f 8c8f | 8000 0000 | c5fe 7f8c | 8e80 0000 | 0049 83e8 | 2848 b8ff | ffff ffff 
            0x00007f89dd1694e0: ffff ffc4 | e2b8 f5c0 | c4e1 fb92 | d062 f17e | aa6f 4c8f | 0562 f17e | 2a7f 4c8e | 05e9 0000 
            0x00007f89dd169500: 0000 4833 | c0c5 f877 | 
          [/MachCode]
          - - - [END] - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
          - - - [BEGIN] - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - - -
          StubRoutines::jint_conjoint_arraycopy_avx3 [0x00007f89dd169520, 0x00007f89dd169a6f] (1359 bytes)
          [MachCode]
....................................................................................................
  10.72%  <total for region 3>

....[Hottest Regions]...............................................................................
  50.83%          c2, level 4  me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub, version 5, compile id 635 
  27.80%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
  10.72%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   1.65%  ld-musl-x86_64.so.1  memset 
   0.74%            libjvm.so  [unknown] 
   0.58%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   0.46%            libjvm.so  [unknown] 
   0.28%            libjvm.so  [unknown] 
   0.27%            libjvm.so  [unknown] 
   0.26%            libjvm.so  [unknown] 
   0.21%            libjvm.so  [unknown] 
   0.20%            libjvm.so  [unknown] 
   0.17%            libjvm.so  [unknown] 
   0.14%            libjvm.so  [unknown] 
   0.10%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   0.10%            libjvm.so  [unknown] 
   0.10%            libjvm.so  [unknown] 
   0.09%            libjvm.so  [unknown] 
   0.09%            libjvm.so  [unknown] 
   0.07%            libjvm.so  [unknown] 
   5.15%  <...other 498 warm regions...>
....................................................................................................
 100.00%  <totals>

....[Hottest Methods (after inlining)]..............................................................
  50.83%          c2, level 4  me.andreasmelone.benchmarks.jmh_generated.ArrayCopyBenchmark_systemArrayCopy_jmhTest::systemArrayCopy_thrpt_jmhStub, version 5, compile id 635 
  39.38%         runtime stub  StubRoutines::jint_disjoint_arraycopy_avx3 
   6.04%            libjvm.so  [unknown] 
   1.66%  ld-musl-x86_64.so.1  memset 
   0.35%                       <unknown> 
   0.07%  ld-musl-x86_64.so.1  __tls_get_addr 
   0.07%  ld-musl-x86_64.so.1  pthread_mutex_lock 
   0.07%  ld-musl-x86_64.so.1  sem_timedwait 
   0.06%  ld-musl-x86_64.so.1  pthread_mutex_unlock 
   0.06%               [vdso]  __vdso_clock_gettime 
   0.05%    [kernel.kallsyms]  entry_SYSCALL_64 
   0.05%    [kernel.kallsyms]  clear_bhb_loop 
   0.04%  ld-musl-x86_64.so.1  [unknown] 
   0.04%  ld-musl-x86_64.so.1  pthread_mutex_timedlock 
   0.04%    [kernel.kallsyms]  asm_sysvec_apic_timer_interrupt 
   0.03%    [kernel.kallsyms]  queued_spin_lock_slowpath 
   0.03%    [kernel.kallsyms]  perf_adjust_freq_unthr_context 
   0.03%    [kernel.kallsyms]  native_write_msr 
   0.03%  ld-musl-x86_64.so.1  pthread_mutex_trylock 
   0.03%    [kernel.kallsyms]  mutex_lock 
   1.03%  <...other 151 warm methods...>
....................................................................................................
 100.00%  <totals>

....[Distribution by Source]........................................................................
  50.83%          c2, level 4
  39.38%         runtime stub
   6.04%            libjvm.so
   2.13%  ld-musl-x86_64.so.1
   1.18%    [kernel.kallsyms]
   0.35%                     
   0.06%               [vdso]
   0.03%          interpreter
   0.00%               kernel
....................................................................................................
 100.00%  <totals>


Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.systemArrayCopy:·class.load":
  ≈ 0 classes/sec

Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.systemArrayCopy:·class.load.norm":
  ≈ 0 classes/op

Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.systemArrayCopy:·class.unload":
  ≈ 0 classes/sec

Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.systemArrayCopy:·class.unload.norm":
  ≈ 0 classes/op

Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.systemArrayCopy:·gc.alloc.rate":
  17795.051 ±(99.9%) 100.196 MB/sec [Average]
  (min, avg, max) = (17555.702, 17795.051, 17896.699), stdev = 93.723
  CI (99.9%): [17694.855, 17895.247] (assumes normal distribution)

Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.systemArrayCopy:·gc.alloc.rate.norm":
  17312.000 ±(99.9%) 0.001 B/op [Average]
  (min, avg, max) = (17312.000, 17312.000, 17312.000), stdev = 0.001
  CI (99.9%): [17312.000, 17312.000] (assumes normal distribution)

Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.systemArrayCopy:·gc.count":
  1098.000 ±(99.9%) 0.001 counts [Sum]
  (min, avg, max) = (72.000, 73.200, 74.000), stdev = 0.561
  CI (99.9%): [1098.000, 1098.000] (assumes normal distribution)

Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.systemArrayCopy:·gc.time":
  1739.000 ±(99.9%) 0.001 ms [Sum]
  (min, avg, max) = (114.000, 115.933, 121.000), stdev = 1.944
  CI (99.9%): [1739.000, 1739.000] (assumes normal distribution)

Secondary result "me.andreasmelone.benchmarks.ArrayCopyBenchmark.systemArrayCopy:·perf":
Perf stats:
--------------------------------------------------

             37987      context-switches                 #    693.0 cs/sec  cs_per_second     
              6420      cpu-migrations                   #    117.1 migrations/sec  migrations_per_second
             11330      page-faults                      #    206.7 faults/sec  page_faults_per_second
          54818.09 msec task-clock                       #      1.3 CPUs  CPUs_utilized       
        8138120156      L1-dcache-load-misses            #    133.8 %  l1d_miss_rate            (35.48%)
     <not counted>      L1-icache-load-misses            #      nan %  l1i_miss_rate          
          98974395      LLC-loads                        #      9.3 %  llc_miss_rate            (14.50%)
          68721294      branch-misses                    #      1.0 %  branch_miss_rate         (21.89%)
        6809161902      branches                         #    124.2 M/sec  branch_frequency     (28.82%)
      129387863170      cpu-cycles                       #      2.4 GHz  cycles_frequency       (36.24%)
       39371120717      instructions                     #      0.3 instructions  insn_per_cycle  (43.47%)
        5990919813      dTLB-loads                       #      0.1 %  dtlb_miss_rate           (46.70%)
                        TopdownL1                        #     62.9 %  tma_backend_bound      
                                                         #     32.2 %  tma_bad_speculation      (49.62%)
                                                         #      1.0 %  tma_frontend_bound       (53.39%)
                                                         #      3.9 %  tma_retiring             (60.02%)

      27.356666369 seconds time elapsed

      82.003796000 seconds user
       3.138975000 seconds sys



             37443      context-switches                 #    686.5 cs/sec  cs_per_second     
              6449      cpu-migrations                   #    118.2 migrations/sec  migrations_per_second
             11370      page-faults                      #    208.5 faults/sec  page_faults_per_second
          54543.87 msec task-clock                       #      1.3 CPUs  CPUs_utilized       
        8102960533      L1-dcache-load-misses            #    134.4 %  l1d_miss_rate            (35.83%)
     <not counted>      L1-icache-load-misses            #      nan %  l1i_miss_rate          
          95740058      LLC-loads                        #      8.8 %  llc_miss_rate            (13.61%)
          68984252      branch-misses                    #      1.0 %  branch_miss_rate         (20.91%)
        6766081865      branches                         #    124.0 M/sec  branch_frequency     (28.14%)
      128492759263      cpu-cycles                       #      2.4 GHz  cycles_frequency       (35.50%)
       39225465645      instructions                     #      0.3 instructions  insn_per_cycle  (42.40%)
        6011902248      dTLB-loads                       #      0.1 %  dtlb_miss_rate           (46.82%)
                        TopdownL1                        #     61.7 %  tma_backend_bound      
                                                         #     33.5 %  tma_bad_speculation      (50.38%)
                                                         #      1.0 %  tma_frontend_bound       (53.46%)
                                                         #      3.9 %  tma_retiring             (60.09%)

      27.346560178 seconds time elapsed

      81.843311000 seconds user
       3.145648000 seconds sys



             38327      context-switches                 #    700.5 cs/sec  cs_per_second     
              6411      cpu-migrations                   #    117.2 migrations/sec  migrations_per_second
             11450      page-faults                      #    209.3 faults/sec  page_faults_per_second
          54715.01 msec task-clock                       #      1.3 CPUs  CPUs_utilized       
        8086363286      L1-dcache-load-misses            #    133.5 %  l1d_miss_rate            (35.60%)
     <not counted>      L1-icache-load-misses            #      nan %  l1i_miss_rate          
          96060513      LLC-loads                        #      9.8 %  llc_miss_rate            (13.90%)
          67051159      branch-misses                    #      1.0 %  branch_miss_rate         (20.89%)
        6776018227      branches                         #    123.8 M/sec  branch_frequency     (28.17%)
      128627651672      cpu-cycles                       #      2.4 GHz  cycles_frequency       (35.36%)
       39194716653      instructions                     #      0.3 instructions  insn_per_cycle  (42.63%)
        5987862506      dTLB-loads                       #      0.1 %  dtlb_miss_rate           (46.72%)
                        TopdownL1                        #     61.2 %  tma_backend_bound      
                                                         #     34.0 %  tma_bad_speculation      (50.51%)
                                                         #      1.0 %  tma_frontend_bound       (53.34%)
                                                         #      3.8 %  tma_retiring             (59.98%)

      27.331921182 seconds time elapsed

      81.861988000 seconds user
       3.150674000 seconds sys
```