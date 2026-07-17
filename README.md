
import pandas as pd

df = pd.read_csv("train.csv")
print(df)

     
      Id  MSSubClass  LotArea Neighborhood  OverallQual  OverallCond  \
0      1          30    11325        NAmes            5            2   
1      2          30     3537      Edwards            1            7   
2      3          30    11685        NAmes            6            1   
3      4          30     8915        NAmes            9            4   
4      5          30    14467      Edwards            5            1   
..   ...         ...      ...          ...          ...          ...   
195  196          60     5810        NAmes            3            9   
196  197          70     3215      CollgCr            7            4   
197  198          70     8215      CollgCr           10            3   
198  199          60     9278      Edwards            3            3   
199  200          70     7203      Somerst            2           10   

     YearBuilt HouseStyle  GrLivArea  BedroomAbvGr  GarageCars  SalePrice  
0         2013     2Story     2434.0             6           3     463518  
1         2005     1.5Fin     3622.0             1           3     189633  
2         1952     1Story     3160.0             5           0     249860  
3         2006     2Story     2764.0             2           2     171040  
4         2003     1.5Fin     3130.0             1           1     379962  
..         ...        ...        ...           ...         ...        ...  
195       1996     2Story     1703.0             4           3     325986  
196       1955     1.5Fin     1486.0             6           1     177661  
197       1988     1.5Fin     3444.0             3           0     423642  
198       1953     2Story     2289.0             5           2     470055  
199       1987     1.5Fin     3214.0             3           3      55920  

[200 rows x 12 columns]

print("\nFirst 10 Rows:")
print(df.head(10))
     
First 10 Rows:
   Id  MSSubClass  LotArea Neighborhood  OverallQual  OverallCond  YearBuilt  \
0   1          30    11325        NAmes            5            2       2013   
1   2          30     3537      Edwards            1            7       2005   
2   3          30    11685        NAmes            6            1       1952   
3   4          30     8915        NAmes            9            4       2006   
4   5          30    14467      Edwards            5            1       2003   
5   6          60     3980      OldTown            9            7       2014   
6   7          70    10278      Edwards           10            1       2011   
7   8          30     8014      Somerst            6            2       2006   
8   9          70     8070      Edwards            1            8       1955   
9  10          70    12603      CollgCr            3            9       1979   

  HouseStyle  GrLivArea  BedroomAbvGr  GarageCars  SalePrice  
0     2Story     2434.0             6           3     463518  
1     1.5Fin     3622.0             1           3     189633  
2     1Story     3160.0             5           0     249860  
3     2Story     2764.0             2           2     171040  
4     1.5Fin     3130.0             1           1     379962  
5     1.5Fin     1277.0             3           2     358061  
6     1Story     3546.0             4           3     398517  
7     1.5Fin     2582.0             1           1     323121  
8     2Story     3381.0             5           4     353130  
9     1Story     3656.0             2           4     337487  

print(df.tail(10))
     
      Id  MSSubClass  LotArea Neighborhood  OverallQual  OverallCond  \
190  191          70    11891      Edwards            3            5   
191  192          60     6184          NaN            1           10   
192  193          70     5426          NaN            6            3   
193  194          20     6191      Somerst            1            5   
194  195          20     5417        NAmes            6            2   
195  196          60     5810        NAmes            3            9   
196  197          70     3215      CollgCr            7            4   
197  198          70     8215      CollgCr           10            3   
198  199          60     9278      Edwards            3            3   
199  200          70     7203      Somerst            2           10   

     YearBuilt HouseStyle  GrLivArea  BedroomAbvGr  GarageCars  SalePrice  
190       2017     2Story     2807.0             4           4     332963  
191       1955     2Story        NaN             3           1     316330  
192       1999     2Story      722.0             6           0     236814  
193       1998     1Story     1829.0             3           2     358903  
194       1958     1Story     3699.0             6           2     264780  
195       1996     2Story     1703.0             4           3     325986  
196       1955     1.5Fin     1486.0             6           1     177661  
197       1988     1.5Fin     3444.0             3           0     423642  
198       1953     2Story     2289.0             5           2     470055  
199       1987     1.5Fin     3214.0             3           3      55920  

print(df.shape)
     
(200, 12)

print("\nColumn Names:")
print(df.columns)
     
Column Names:
Index(['Id', 'MSSubClass', 'LotArea', 'Neighborhood', 'OverallQual',
       'OverallCond', 'YearBuilt', 'HouseStyle', 'GrLivArea', 'BedroomAbvGr',
       'GarageCars', 'SalePrice'],
      dtype='object')

print(df.dtypes)
     
Id                int64
MSSubClass        int64
LotArea           int64
Neighborhood     object
OverallQual       int64
OverallCond       int64
YearBuilt         int64
HouseStyle       object
GrLivArea       float64
BedroomAbvGr      int64
GarageCars        int64
SalePrice         int64
dtype: object

df.info()
     
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 200 entries, 0 to 199
Data columns (total 12 columns):
 #   Column        Non-Null Count  Dtype  
---  ------        --------------  -----  
 0   Id            200 non-null    int64  
 1   MSSubClass    200 non-null    int64  
 2   LotArea       200 non-null    int64  
 3   Neighborhood  190 non-null    object 
 4   OverallQual   200 non-null    int64  
 5   OverallCond   200 non-null    int64  
 6   YearBuilt     200 non-null    int64  
 7   HouseStyle    200 non-null    object 
 8   GrLivArea     190 non-null    float64
 9   BedroomAbvGr  200 non-null    int64  
 10  GarageCars    200 non-null    int64  
 11  SalePrice     200 non-null    int64  
dtypes: float64(1), int64(9), object(2)
memory usage: 18.9+ KB

print(df.describe())

     
               Id  MSSubClass       LotArea  OverallQual  OverallCond  \
count  200.000000  200.000000    200.000000   200.000000   200.000000   
mean   100.500000   46.000000   8046.850000     5.700000     5.335000   
std     57.879185   19.848674   3628.766915     2.936514     3.012999   
min      1.000000   20.000000   2013.000000     1.000000     1.000000   
25%     50.750000   30.000000   4918.000000     3.000000     3.000000   
50%    100.500000   60.000000   8047.500000     6.000000     5.000000   
75%    150.250000   60.000000  11390.250000     8.000000     8.000000   
max    200.000000   70.000000  14891.000000    10.000000    10.000000   

         YearBuilt    GrLivArea  BedroomAbvGr  GarageCars      SalePrice  
count   200.000000   190.000000     200.00000  200.000000     200.000000  
mean   1985.150000  2389.089474       3.59500    2.100000  283385.915000  
std      21.229246   992.762442       1.60745    1.459676  128665.406668  
min    1950.000000   506.000000       1.00000    0.000000   55697.000000  
25%    1967.000000  1603.750000       2.00000    1.000000  173477.000000  
50%    1984.500000  2467.500000       3.00000    2.000000  300837.000000  
75%    2004.000000  3207.250000       5.00000    3.000000  386770.250000  
max    2019.000000  4000.000000       6.00000    4.000000  499399.000000  

print(df.duplicated().sum())
     
0

print(df.isnull().sum())

     
Id               0
MSSubClass       0
LotArea          0
Neighborhood    10
OverallQual      0
OverallCond      0
YearBuilt        0
HouseStyle       0
GrLivArea       10
BedroomAbvGr     0
GarageCars       0
SalePrice        0
dtype: int64

print(df.isnull().sum().sum())
     
20

print(df.isnull().sum()[df.isnull().sum() > 0])
     
Neighborhood    10
GrLivArea       10
dtype: int64

print((df.isnull().sum() / len(df)) * 100)
     
Id              0.0
MSSubClass      0.0
LotArea         0.0
Neighborhood    5.0
OverallQual     0.0
OverallCond     0.0
YearBuilt       0.0
HouseStyle      0.0
GrLivArea       5.0
BedroomAbvGr    0.0
GarageCars      0.0
SalePrice       0.0
dtype: float64

print(df.isnull().sum().idxmax())
print("Missing Values:", df.isnull().sum().max())
     
Neighborhood
Missing Values: 10

df["Neighborhood"] = df["Neighborhood"].fillna(df["Neighborhood"].mode()[0])
     

df["LotArea"] = df["LotArea"].fillna(df["LotArea"].median())
     

df["OverallQual"] = df["OverallQual"].fillna(df["OverallQual"].median())
     

df["OverallCond"] = df["OverallCond"].fillna(df["OverallCond"].median())
     

df["HouseStyle"] = df["HouseStyle"].fillna(df["HouseStyle"].mode()[0])
     

df["GarageCars"] = df["GarageCars"].fillna(0)
     

threshold = len(df) * 0.5
df = df.dropna(axis=1, thresh=threshold)

print("Updated Dataset Information:")
df.info()
     
Updated Dataset Information:
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 200 entries, 0 to 199
Data columns (total 12 columns):
 #   Column        Non-Null Count  Dtype  
---  ------        --------------  -----  
 0   Id            200 non-null    int64  
 1   MSSubClass    200 non-null    int64  
 2   LotArea       200 non-null    int64  
 3   Neighborhood  200 non-null    object 
 4   OverallQual   200 non-null    int64  
 5   OverallCond   200 non-null    int64  
 6   YearBuilt     200 non-null    int64  
 7   HouseStyle    200 non-null    object 
 8   GrLivArea     190 non-null    float64
 9   BedroomAbvGr  200 non-null    int64  
 10  GarageCars    200 non-null    int64  
 11  SalePrice     200 non-null    int64  
dtypes: float64(1), int64(9), object(2)
memory usage: 18.9+ KB
