
```scala
[1] val df = spark.read.parquet("/home/hadi/tpcds-parquet/1g/date_dim").filter("d_year == 2001")
[2] df.collect
```

### Getting schema

Line 1 will run a job to get the schema:

  ![image](https://user-images.githubusercontent.com/628106/202624029-9a7dfbca-a20c-448b-8aca-bf53c0b1b683.png)

### Collect

Line 2 does the execution.

#### Physical Plan

![image](https://user-images.githubusercontent.com/628106/202624338-593a7084-e993-4506-855e-5a567d77c4e2.png)

#### RDD DAG

![image](https://user-images.githubusercontent.com/628106/202624451-3cd8adb0-deb1-4f95-9d08-98cc3c68a4a8.png)

#### Generated Code

```scala
import org.apache.spark.sql.execution.debug._
df.debugCodegen
```

```scala
Found 1 WholeStageCodegen subtrees.
== Subtree 1 / 1 (maxMethodCodeSize:2080; maxConstantPoolSize:136(0.21% used); numInnerClasses:0) ==
*(1) Filter (isnotnull(d_year#6) AND (d_year#6 = 2001))
+- *(1) ColumnarToRow
   +- FileScan parquet [d_date_sk#0,d_date_id#1,d_date#2,d_month_seq#3,d_week_seq#4,d_quarter_seq#5,d_year#6,d_dow#7,d_moy#8,d_dom#9,d_qoy#10,d_fy_year#11,d_fy_quarter_seq#12,d_fy_week_seq#13,d_day_name#14,d_quarter_name#15,d_holiday#16,d_weekend#17,d_following_holiday#18,d_first_dom#19,d_last_dom#20,d_same_day_ly#21,d_same_day_lq#22,d_current_day#23,... 4 more fields] Batched: true, DataFilters: [isnotnull(d_year#6), (d_year#6 = 2001)], Format: Parquet, Location: InMemoryFileIndex(1 paths)[file:/home/hadi/tpcds-parquet/1g/date_dim], PartitionFilters: [], PushedFilters: [IsNotNull(d_year), EqualTo(d_year,2001)], ReadSchema: struct<d_date_sk:int,d_date_id:string,d_date:date,d_month_seq:int,d_week_seq:int,d_quarter_seq:in...

Generated code:
/* 001 */ public Object generate(Object[] references) {
/* 002 */   return new GeneratedIteratorForCodegenStage1(references);
/* 003 */ }
/* 004 */
/* 005 */ // codegenStageId=1
/* 006 */ final class GeneratedIteratorForCodegenStage1 extends org.apache.spark.sql.execution.BufferedRowIterator {
/* 007 */   private Object[] references;
/* 008 */   private scala.collection.Iterator[] inputs;
/* 009 */   private int columnartorow_batchIdx_0;
/* 010 */   private org.apache.spark.sql.execution.vectorized.OnHeapColumnVector[] columnartorow_mutableStateArray_2 = new org.apache.spark.sql.execution.vectorized.OnHeapColumnVector[28];
/* 011 */   private org.apache.spark.sql.catalyst.expressions.codegen.UnsafeRowWriter[] columnartorow_mutableStateArray_3 = new org.apache.spark.sql.catalyst.expressions.codegen.UnsafeRowWriter[2];
/* 012 */   private org.apache.spark.sql.vectorized.ColumnarBatch[] columnartorow_mutableStateArray_1 = new org.apache.spark.sql.vectorized.ColumnarBatch[1];
/* 013 */   private scala.collection.Iterator[] columnartorow_mutableStateArray_0 = new scala.collection.Iterator[1];
/* 014 */
/* 015 */   public GeneratedIteratorForCodegenStage1(Object[] references) {
/* 016 */     this.references = references;
/* 017 */   }
/* 018 */
/* 019 */   public void init(int index, scala.collection.Iterator[] inputs) {
/* 020 */     partitionIndex = index;
/* 021 */     this.inputs = inputs;
/* 022 */     columnartorow_mutableStateArray_0[0] = inputs[0];
/* 023 */
/* 024 */     columnartorow_mutableStateArray_3[0] = new org.apache.spark.sql.catalyst.expressions.codegen.UnsafeRowWriter(28, 352);
/* 025 */     columnartorow_mutableStateArray_3[1] = new org.apache.spark.sql.catalyst.expressions.codegen.UnsafeRowWriter(28, 352);
/* 026 */
/* 027 */   }
/* 028 */
/* 029 */   private void columnartorow_nextBatch_0() throws java.io.IOException {
/* 030 */     if (columnartorow_mutableStateArray_0[0].hasNext()) {
/* 031 */       columnartorow_mutableStateArray_1[0] = (org.apache.spark.sql.vectorized.ColumnarBatch)columnartorow_mutableStateArray_0[0].next();
/* 032 */       ((org.apache.spark.sql.execution.metric.SQLMetric) references[1] /* numInputBatches */).add(1);
/* 033 */       ((org.apache.spark.sql.execution.metric.SQLMetric) references[0] /* numOutputRows */).add(columnartorow_mutableStateArray_1[0].numRows());
/* 034 */       columnartorow_batchIdx_0 = 0;
/* 035 */       columnartorow_mutableStateArray_2[0] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(0);
/* 036 */       columnartorow_mutableStateArray_2[1] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(1);
/* 037 */       columnartorow_mutableStateArray_2[2] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(2);
/* 038 */       columnartorow_mutableStateArray_2[3] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(3);
/* 039 */       columnartorow_mutableStateArray_2[4] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(4);
/* 040 */       columnartorow_mutableStateArray_2[5] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(5);
/* 041 */       columnartorow_mutableStateArray_2[6] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(6);
/* 042 */       columnartorow_mutableStateArray_2[7] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(7);
/* 043 */       columnartorow_mutableStateArray_2[8] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(8);
/* 044 */       columnartorow_mutableStateArray_2[9] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(9);
/* 045 */       columnartorow_mutableStateArray_2[10] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(10);
/* 046 */       columnartorow_mutableStateArray_2[11] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(11);
/* 047 */       columnartorow_mutableStateArray_2[12] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(12);
/* 048 */       columnartorow_mutableStateArray_2[13] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(13);
/* 049 */       columnartorow_mutableStateArray_2[14] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(14);
/* 050 */       columnartorow_mutableStateArray_2[15] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(15);
/* 051 */       columnartorow_mutableStateArray_2[16] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(16);
/* 052 */       columnartorow_mutableStateArray_2[17] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(17);
/* 053 */       columnartorow_mutableStateArray_2[18] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(18);
/* 054 */       columnartorow_mutableStateArray_2[19] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(19);
/* 055 */       columnartorow_mutableStateArray_2[20] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(20);
/* 056 */       columnartorow_mutableStateArray_2[21] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(21);                                                                                                        /* 057 */       columnartorow_mutableStateArray_2[22] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(22);
/* 058 */       columnartorow_mutableStateArray_2[23] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(23);
/* 059 */       columnartorow_mutableStateArray_2[24] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(24);
/* 060 */       columnartorow_mutableStateArray_2[25] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(25);
/* 061 */       columnartorow_mutableStateArray_2[26] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(26);
/* 062 */       columnartorow_mutableStateArray_2[27] = (org.apache.spark.sql.execution.vectorized.OnHeapColumnVector) columnartorow_mutableStateArray_1[0].column(27);
/* 063 */
/* 064 */     }
/* 065 */   }
/* 066 */
/* 067 */   protected void processNext() throws java.io.IOException {
/* 068 */     if (columnartorow_mutableStateArray_1[0] == null) {
/* 069 */       columnartorow_nextBatch_0();
/* 070 */     }
/* 071 */     while ( columnartorow_mutableStateArray_1[0] != null) {
/* 072 */       int columnartorow_numRows_0 = columnartorow_mutableStateArray_1[0].numRows();
/* 073 */       int columnartorow_localEnd_0 = columnartorow_numRows_0 - columnartorow_batchIdx_0;
/* 074 */       for (int columnartorow_localIdx_0 = 0; columnartorow_localIdx_0 < columnartorow_localEnd_0; columnartorow_localIdx_0++) {
/* 075 */         int columnartorow_rowIdx_0 = columnartorow_batchIdx_0 + columnartorow_localIdx_0;
/* 076 */         do {
/* 077 */           boolean columnartorow_isNull_6 = columnartorow_mutableStateArray_2[6].isNullAt(columnartorow_rowIdx_0);
/* 078 */           int columnartorow_value_6 = columnartorow_isNull_6 ? -1 : (columnartorow_mutableStateArray_2[6].getInt(columnartorow_rowIdx_0));
/* 079 */
/* 080 */           boolean filter_value_2 = !columnartorow_isNull_6;
/* 081 */           if (!filter_value_2) continue;
/* 082 */
/* 083 */           boolean filter_value_3 = false;
/* 084 */           filter_value_3 = columnartorow_value_6 == 2001;
/* 085 */           if (!filter_value_3) continue;
/* 086 */
/* 087 */           ((org.apache.spark.sql.execution.metric.SQLMetric) references[2] /* numOutputRows */).add(1);
/* 088 */
/* 089 */           boolean columnartorow_isNull_0 = columnartorow_mutableStateArray_2[0].isNullAt(columnartorow_rowIdx_0);
/* 090 */           int columnartorow_value_0 = columnartorow_isNull_0 ? -1 : (columnartorow_mutableStateArray_2[0].getInt(columnartorow_rowIdx_0));
/* 091 */           boolean columnartorow_isNull_1 = columnartorow_mutableStateArray_2[1].isNullAt(columnartorow_rowIdx_0);
/* 092 */           UTF8String columnartorow_value_1 = columnartorow_isNull_1 ? null : (columnartorow_mutableStateArray_2[1].getUTF8String(columnartorow_rowIdx_0));
/* 093 */           boolean columnartorow_isNull_2 = columnartorow_mutableStateArray_2[2].isNullAt(columnartorow_rowIdx_0);
/* 094 */           int columnartorow_value_2 = columnartorow_isNull_2 ? -1 : (columnartorow_mutableStateArray_2[2].getInt(columnartorow_rowIdx_0));
/* 095 */           boolean columnartorow_isNull_3 = columnartorow_mutableStateArray_2[3].isNullAt(columnartorow_rowIdx_0);
/* 096 */           int columnartorow_value_3 = columnartorow_isNull_3 ? -1 : (columnartorow_mutableStateArray_2[3].getInt(columnartorow_rowIdx_0));
/* 097 */           boolean columnartorow_isNull_4 = columnartorow_mutableStateArray_2[4].isNullAt(columnartorow_rowIdx_0);
/* 098 */           int columnartorow_value_4 = columnartorow_isNull_4 ? -1 : (columnartorow_mutableStateArray_2[4].getInt(columnartorow_rowIdx_0));
/* 099 */           boolean columnartorow_isNull_5 = columnartorow_mutableStateArray_2[5].isNullAt(columnartorow_rowIdx_0);
/* 100 */           int columnartorow_value_5 = columnartorow_isNull_5 ? -1 : (columnartorow_mutableStateArray_2[5].getInt(columnartorow_rowIdx_0));
/* 101 */           boolean columnartorow_isNull_7 = columnartorow_mutableStateArray_2[7].isNullAt(columnartorow_rowIdx_0);
/* 102 */           int columnartorow_value_7 = columnartorow_isNull_7 ? -1 : (columnartorow_mutableStateArray_2[7].getInt(columnartorow_rowIdx_0));
/* 103 */           boolean columnartorow_isNull_8 = columnartorow_mutableStateArray_2[8].isNullAt(columnartorow_rowIdx_0);
/* 104 */           int columnartorow_value_8 = columnartorow_isNull_8 ? -1 : (columnartorow_mutableStateArray_2[8].getInt(columnartorow_rowIdx_0));
/* 105 */           boolean columnartorow_isNull_9 = columnartorow_mutableStateArray_2[9].isNullAt(columnartorow_rowIdx_0);
/* 106 */           int columnartorow_value_9 = columnartorow_isNull_9 ? -1 : (columnartorow_mutableStateArray_2[9].getInt(columnartorow_rowIdx_0));
/* 107 */           boolean columnartorow_isNull_10 = columnartorow_mutableStateArray_2[10].isNullAt(columnartorow_rowIdx_0);
/* 108 */           int columnartorow_value_10 = columnartorow_isNull_10 ? -1 : (columnartorow_mutableStateArray_2[10].getInt(columnartorow_rowIdx_0));
/* 109 */           boolean columnartorow_isNull_11 = columnartorow_mutableStateArray_2[11].isNullAt(columnartorow_rowIdx_0);
/* 110 */           int columnartorow_value_11 = columnartorow_isNull_11 ? -1 : (columnartorow_mutableStateArray_2[11].getInt(columnartorow_rowIdx_0));
/* 111 */           boolean columnartorow_isNull_12 = columnartorow_mutableStateArray_2[12].isNullAt(columnartorow_rowIdx_0);
/* 112 */           int columnartorow_value_12 = columnartorow_isNull_12 ? -1 : (columnartorow_mutableStateArray_2[12].getInt(columnartorow_rowIdx_0));
/* 113 */           boolean columnartorow_isNull_13 = columnartorow_mutableStateArray_2[13].isNullAt(columnartorow_rowIdx_0);
/* 114 */           int columnartorow_value_13 = columnartorow_isNull_13 ? -1 : (columnartorow_mutableStateArray_2[13].getInt(columnartorow_rowIdx_0));
/* 115 */           boolean columnartorow_isNull_14 = columnartorow_mutableStateArray_2[14].isNullAt(columnartorow_rowIdx_0);
/* 116 */           UTF8String columnartorow_value_14 = columnartorow_isNull_14 ? null : (columnartorow_mutableStateArray_2[14].getUTF8String(columnartorow_rowIdx_0));
/* 117 */           boolean columnartorow_isNull_15 = columnartorow_mutableStateArray_2[15].isNullAt(columnartorow_rowIdx_0);
/* 118 */           UTF8String columnartorow_value_15 = columnartorow_isNull_15 ? null : (columnartorow_mutableStateArray_2[15].getUTF8String(columnartorow_rowIdx_0));
/* 119 */           boolean columnartorow_isNull_16 = columnartorow_mutableStateArray_2[16].isNullAt(columnartorow_rowIdx_0);
/* 120 */           UTF8String columnartorow_value_16 = columnartorow_isNull_16 ? null : (columnartorow_mutableStateArray_2[16].getUTF8String(columnartorow_rowIdx_0));
/* 121 */           boolean columnartorow_isNull_17 = columnartorow_mutableStateArray_2[17].isNullAt(columnartorow_rowIdx_0);
/* 122 */           UTF8String columnartorow_value_17 = columnartorow_isNull_17 ? null : (columnartorow_mutableStateArray_2[17].getUTF8String(columnartorow_rowIdx_0));
/* 123 */           boolean columnartorow_isNull_18 = columnartorow_mutableStateArray_2[18].isNullAt(columnartorow_rowIdx_0);                                                                                                                                                  /* 124 */           UTF8String columnartorow_value_18 = columnartorow_isNull_18 ? null : (columnartorow_mutableStateArray_2[18].getUTF8String(columnartorow_rowIdx_0));
/* 125 */           boolean columnartorow_isNull_19 = columnartorow_mutableStateArray_2[19].isNullAt(columnartorow_rowIdx_0);
/* 126 */           int columnartorow_value_19 = columnartorow_isNull_19 ? -1 : (columnartorow_mutableStateArray_2[19].getInt(columnartorow_rowIdx_0));
/* 127 */           boolean columnartorow_isNull_20 = columnartorow_mutableStateArray_2[20].isNullAt(columnartorow_rowIdx_0);
/* 128 */           int columnartorow_value_20 = columnartorow_isNull_20 ? -1 : (columnartorow_mutableStateArray_2[20].getInt(columnartorow_rowIdx_0));
/* 129 */           boolean columnartorow_isNull_21 = columnartorow_mutableStateArray_2[21].isNullAt(columnartorow_rowIdx_0);
/* 130 */           int columnartorow_value_21 = columnartorow_isNull_21 ? -1 : (columnartorow_mutableStateArray_2[21].getInt(columnartorow_rowIdx_0));
/* 131 */           boolean columnartorow_isNull_22 = columnartorow_mutableStateArray_2[22].isNullAt(columnartorow_rowIdx_0);
/* 132 */           int columnartorow_value_22 = columnartorow_isNull_22 ? -1 : (columnartorow_mutableStateArray_2[22].getInt(columnartorow_rowIdx_0));
/* 133 */           boolean columnartorow_isNull_23 = columnartorow_mutableStateArray_2[23].isNullAt(columnartorow_rowIdx_0);
/* 134 */           UTF8String columnartorow_value_23 = columnartorow_isNull_23 ? null : (columnartorow_mutableStateArray_2[23].getUTF8String(columnartorow_rowIdx_0));
/* 135 */           boolean columnartorow_isNull_24 = columnartorow_mutableStateArray_2[24].isNullAt(columnartorow_rowIdx_0);
/* 136 */           UTF8String columnartorow_value_24 = columnartorow_isNull_24 ? null : (columnartorow_mutableStateArray_2[24].getUTF8String(columnartorow_rowIdx_0));
/* 137 */           boolean columnartorow_isNull_25 = columnartorow_mutableStateArray_2[25].isNullAt(columnartorow_rowIdx_0);
/* 138 */           UTF8String columnartorow_value_25 = columnartorow_isNull_25 ? null : (columnartorow_mutableStateArray_2[25].getUTF8String(columnartorow_rowIdx_0));
/* 139 */           boolean columnartorow_isNull_26 = columnartorow_mutableStateArray_2[26].isNullAt(columnartorow_rowIdx_0);
/* 140 */           UTF8String columnartorow_value_26 = columnartorow_isNull_26 ? null : (columnartorow_mutableStateArray_2[26].getUTF8String(columnartorow_rowIdx_0));
/* 141 */           boolean columnartorow_isNull_27 = columnartorow_mutableStateArray_2[27].isNullAt(columnartorow_rowIdx_0);
/* 142 */           UTF8String columnartorow_value_27 = columnartorow_isNull_27 ? null : (columnartorow_mutableStateArray_2[27].getUTF8String(columnartorow_rowIdx_0));
/* 143 */           columnartorow_mutableStateArray_3[1].reset();
/* 144 */
/* 145 */           columnartorow_mutableStateArray_3[1].zeroOutNullBytes();
/* 146 */
/* 147 */           if (columnartorow_isNull_0) {
/* 148 */             columnartorow_mutableStateArray_3[1].setNullAt(0);
/* 149 */           } else {
/* 150 */             columnartorow_mutableStateArray_3[1].write(0, columnartorow_value_0);
/* 151 */           }
/* 152 */
/* 153 */           if (columnartorow_isNull_1) {
/* 154 */             columnartorow_mutableStateArray_3[1].setNullAt(1);
/* 155 */           } else {
/* 156 */             columnartorow_mutableStateArray_3[1].write(1, columnartorow_value_1);
/* 157 */           }
/* 158 */
/* 159 */           if (columnartorow_isNull_2) {
/* 160 */             columnartorow_mutableStateArray_3[1].setNullAt(2);
/* 161 */           } else {
/* 162 */             columnartorow_mutableStateArray_3[1].write(2, columnartorow_value_2);
/* 163 */           }
/* 164 */
/* 165 */           if (columnartorow_isNull_3) {
/* 166 */             columnartorow_mutableStateArray_3[1].setNullAt(3);
/* 167 */           } else {
/* 168 */             columnartorow_mutableStateArray_3[1].write(3, columnartorow_value_3);
/* 169 */           }
/* 170 */
/* 171 */           if (columnartorow_isNull_4) {
/* 172 */             columnartorow_mutableStateArray_3[1].setNullAt(4);
/* 173 */           } else {
/* 174 */             columnartorow_mutableStateArray_3[1].write(4, columnartorow_value_4);
/* 175 */           }
/* 176 */
/* 177 */           if (columnartorow_isNull_5) {
/* 178 */             columnartorow_mutableStateArray_3[1].setNullAt(5);
/* 179 */           } else {
/* 180 */             columnartorow_mutableStateArray_3[1].write(5, columnartorow_value_5);
/* 181 */           }
/* 182 */
/* 183 */           columnartorow_mutableStateArray_3[1].write(6, columnartorow_value_6);
/* 184 */
/* 185 */           if (columnartorow_isNull_7) {
/* 186 */             columnartorow_mutableStateArray_3[1].setNullAt(7);
/* 187 */           } else {
/* 188 */             columnartorow_mutableStateArray_3[1].write(7, columnartorow_value_7);
/* 189 */           }
/* 190 */                                                                                                                                                                                                                                                                       /* 191 */           if (columnartorow_isNull_8) {
/* 192 */             columnartorow_mutableStateArray_3[1].setNullAt(8);
/* 193 */           } else {
/* 194 */             columnartorow_mutableStateArray_3[1].write(8, columnartorow_value_8);
/* 195 */           }
/* 196 */
/* 197 */           if (columnartorow_isNull_9) {
/* 198 */             columnartorow_mutableStateArray_3[1].setNullAt(9);
/* 199 */           } else {
/* 200 */             columnartorow_mutableStateArray_3[1].write(9, columnartorow_value_9);
/* 201 */           }
/* 202 */
/* 203 */           if (columnartorow_isNull_10) {
/* 204 */             columnartorow_mutableStateArray_3[1].setNullAt(10);
/* 205 */           } else {
/* 206 */             columnartorow_mutableStateArray_3[1].write(10, columnartorow_value_10);
/* 207 */           }
/* 208 */
/* 209 */           if (columnartorow_isNull_11) {
/* 210 */             columnartorow_mutableStateArray_3[1].setNullAt(11);
/* 211 */           } else {
/* 212 */             columnartorow_mutableStateArray_3[1].write(11, columnartorow_value_11);
/* 213 */           }
/* 214 */
/* 215 */           if (columnartorow_isNull_12) {
/* 216 */             columnartorow_mutableStateArray_3[1].setNullAt(12);
/* 217 */           } else {
/* 218 */             columnartorow_mutableStateArray_3[1].write(12, columnartorow_value_12);
/* 219 */           }
/* 220 */
/* 221 */           if (columnartorow_isNull_13) {
/* 222 */             columnartorow_mutableStateArray_3[1].setNullAt(13);
/* 223 */           } else {
/* 224 */             columnartorow_mutableStateArray_3[1].write(13, columnartorow_value_13);
/* 225 */           }
/* 226 */
/* 227 */           if (columnartorow_isNull_14) {
/* 228 */             columnartorow_mutableStateArray_3[1].setNullAt(14);
/* 229 */           } else {
/* 230 */             columnartorow_mutableStateArray_3[1].write(14, columnartorow_value_14);
/* 231 */           }
/* 232 */
/* 233 */           if (columnartorow_isNull_15) {
/* 234 */             columnartorow_mutableStateArray_3[1].setNullAt(15);
/* 235 */           } else {
/* 236 */             columnartorow_mutableStateArray_3[1].write(15, columnartorow_value_15);
/* 237 */           }
/* 238 */
/* 239 */           if (columnartorow_isNull_16) {
/* 240 */             columnartorow_mutableStateArray_3[1].setNullAt(16);
/* 241 */           } else {
/* 242 */             columnartorow_mutableStateArray_3[1].write(16, columnartorow_value_16);
/* 243 */           }
/* 244 */
/* 245 */           if (columnartorow_isNull_17) {
/* 246 */             columnartorow_mutableStateArray_3[1].setNullAt(17);
/* 247 */           } else {
/* 248 */             columnartorow_mutableStateArray_3[1].write(17, columnartorow_value_17);
/* 249 */           }
/* 250 */
/* 251 */           if (columnartorow_isNull_18) {
/* 252 */             columnartorow_mutableStateArray_3[1].setNullAt(18);
/* 253 */           } else {
/* 254 */             columnartorow_mutableStateArray_3[1].write(18, columnartorow_value_18);
/* 255 */           }
/* 256 */
/* 257 */           if (columnartorow_isNull_19) {
/* 258 */             columnartorow_mutableStateArray_3[1].setNullAt(19);
/* 259 */           } else {
/* 260 */             columnartorow_mutableStateArray_3[1].write(19, columnartorow_value_19);
/* 261 */           }
/* 262 */
/* 263 */           if (columnartorow_isNull_20) {
/* 264 */             columnartorow_mutableStateArray_3[1].setNullAt(20);
/* 265 */           } else {
/* 266 */             columnartorow_mutableStateArray_3[1].write(20, columnartorow_value_20);
/* 267 */           }
/* 268 */
/* 269 */           if (columnartorow_isNull_21) {
/* 270 */             columnartorow_mutableStateArray_3[1].setNullAt(21);
/* 271 */           } else {
/* 272 */             columnartorow_mutableStateArray_3[1].write(21, columnartorow_value_21);
/* 273 */           }
/* 274 */
/* 275 */           if (columnartorow_isNull_22) {
/* 276 */             columnartorow_mutableStateArray_3[1].setNullAt(22);
/* 277 */           } else {
/* 278 */             columnartorow_mutableStateArray_3[1].write(22, columnartorow_value_22);
/* 279 */           }
/* 280 */
/* 281 */           if (columnartorow_isNull_23) {
/* 282 */             columnartorow_mutableStateArray_3[1].setNullAt(23);
/* 283 */           } else {
/* 284 */             columnartorow_mutableStateArray_3[1].write(23, columnartorow_value_23);
/* 285 */           }
/* 286 */
/* 287 */           if (columnartorow_isNull_24) {
/* 288 */             columnartorow_mutableStateArray_3[1].setNullAt(24);
/* 289 */           } else {
/* 290 */             columnartorow_mutableStateArray_3[1].write(24, columnartorow_value_24);
/* 291 */           }
/* 292 */
/* 293 */           if (columnartorow_isNull_25) {
/* 294 */             columnartorow_mutableStateArray_3[1].setNullAt(25);
/* 295 */           } else {
/* 296 */             columnartorow_mutableStateArray_3[1].write(25, columnartorow_value_25);
/* 297 */           }
/* 298 */
/* 299 */           if (columnartorow_isNull_26) {
/* 300 */             columnartorow_mutableStateArray_3[1].setNullAt(26);
/* 301 */           } else {
/* 302 */             columnartorow_mutableStateArray_3[1].write(26, columnartorow_value_26);
/* 303 */           }
/* 304 */
/* 305 */           if (columnartorow_isNull_27) {
/* 306 */             columnartorow_mutableStateArray_3[1].setNullAt(27);
/* 307 */           } else {
/* 308 */             columnartorow_mutableStateArray_3[1].write(27, columnartorow_value_27);
/* 309 */           }
/* 310 */           append((columnartorow_mutableStateArray_3[1].getRow()));
/* 311 */
/* 312 */         } while(false);
/* 313 */         if (shouldStop()) { columnartorow_batchIdx_0 = columnartorow_rowIdx_0 + 1; return; }
/* 314 */       }
/* 315 */       columnartorow_batchIdx_0 = columnartorow_numRows_0;
/* 316 */       columnartorow_mutableStateArray_1[0] = null;
/* 317 */       columnartorow_nextBatch_0();
/* 318 */     }
/* 319 */   }
/* 320 */
/* 321 */ }
```
