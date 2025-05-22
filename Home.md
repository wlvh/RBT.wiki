Welcome to the RBT wiki!
# 冷启动阶段
### 1，执行trading_data_process.py库里的get_binance_bars函数，下载比特币1分钟级数据。
### 2，执行trading_data_pipeline.py，将比特币数据更新到最新一天（东0区），并检查和填充空缺数据（币安交易所停机时间没有比特币数据，这些数据不填充），检查数据格式，检查是否有重复数据（少量不影响）。
### 3，执行allocata.sh脚本，将指定日期，target，time period的交易策略进行优化。（nohup ./allocate.sh > allocate_output.log 2>&1 &）
### 4，执行check_test_intergret.py,检查计算的交易策略是否有遗漏（云计算平台有逐出特性）。输出为processed_errors.json。
### 5，执行fill_process_opt_gap.sh,读取processed_errors.json,调用rolling.py将空缺的交易策略进行补全。
1，每次执行完fill_process_opt_gap.sh，都要执行check_test_intergret.py，检查是否有遗漏。
### 6，执行calculate_divisible_dates.py，计算当前日期和交易策略的最新日期之间的间隔，输出需要更新的日期。注：交易策略会调用未来数据进行apply，周期是3，6，9天。也就是说更新的日期其实不会是当前日期，而是：间隔-（间隔//6）-6。具体逻辑请阅读代码。输出为：'opt_date_to_the_latest_date.json'。
### 7，复制'opt_date_to_the_latest_date.json'里的日期，再度执行allocata.sh。然后反复执行4，5，一直到没有遗漏为止。
### 8，确定交易策略和数据都为最新后，调用select_stragegy_model.py。获取如何选择最优交易策略的权重参数。
#### 8.1，issue：
* 函数需要设置优化和调用2个阶段，优化直接输出参数。调用输出参数和每个阶段选择的交易策略。
* opt_time_span需要补齐。
* 强化学习模式。
#### 8.2 nohup ./Using_rolling_strategy.sh > Using_rolling_strategy.log 2>&1 &
### 9，使用权重参数计算最新一期的交易策略，选择最优策略进行交易（待开发）

# 策略启动之后每交易周期执行：
## 1，执行trading_data_pipeline.py，将比特币数据更新到最新一天（东0区），并检查和填充空缺数据（币安交易所停机时间没有比特币数据，这些数据不填充），检查数据格式，检查是否有重复数据（少量不影响）。更新区块链数据（东0区）
## 2.1，直接执行allocata.sh脚本，将优化周期改为5，这样就可以更新过去9天的策略的apply周期。（nohup ./allocate.sh > allocate_output.log 2>&1 &）
## 2.2 同步执行fore_statue.sh，更新比特币涨跌预测模型
## 3，执行calculate_divisible_dates.py，确认更新日期（注意看最后一行的注释，确定好真正的更新日期）
## 4，从opt_date_to_the_latest_date复制日期，去除逗号，将其输入并执行allocata.sh脚本，将指定日期，target，time period的交易策略进行优化。（nohup ./allocate.sh > allocate_output.log 2>&1 &）
## 5，执行check_test_intergret.py,将所有的json文件整合在一起，并检查计算的交易策略是否有遗漏（云计算平台有逐出特性）。输出为processed_errors.json。
## 6，执行fill_process_opt_gap.sh,读取processed_errors.json,调用rolling.py将空缺的交易策略进行补全。(nohup ./fill_process_opt_gap.sh > output_fill.txt 2>&1 &)
1，每次执行完fill_process_opt_gap.sh，都要执行check_test_intergret.py，检查是否有遗漏。
## 7，执行check_test_intergret.py,将所有的json文件整合在一起，并检查计算的交易策略是否有遗漏（云计算平台有逐出特性）。输出为processed_errors.json。
## 8，执行process_opt_for_model.py 将字典进行切分。并且添加参数平滑集。
## 9，更新strategy_backtest_eval.py脚本里的end_date为最新日期的上一个星期然后执行脚本，计算每个超参数组合的夏普比率，并输出'future_trading/strategy_lists.json'
// ## 9，执行Using_rolling_strategy.sh，更新select_model的参数。
// 记得更新脚本的日期 \
// nohup ./Using_rolling_strategy.sh > Using_rolling_strategy.log 2>&1 &
## 10，cd到future_trading目录，./future_main.sh
## 11，执行apply_selected_para.py，输出2个json文件：max_target_dict_list, apply_json_values_list
nohup /usr/bin/python3 /home/WLH_trade/0615/trading/apply_selected_para.py > /home/WLH_trade/0615/trading/apply_selected_para.log 2>&1 &
### 前12小时：交易数据更新，策略优化参数更新。（end_date日期为当前日期-6天）激进和中庸需要，保守不需要，因为保守时间跨度足够长。
策略优化参数更新大概需要45*200，9000秒-3小时。
### 前9小时，交易数据更新，策略优化参数更新，选择策略模型根据前12小时的策略优化参数结果开始更新（end_date日期为当前日期-6天）
### 前3小时，交易数据更新，策略优化参数更新，选择策略模型根据前9小时的策略优化参数结果开始更新（end_date日期为当前日期-6天）
### 前1小时，交易数据更新，策略优化参数更新，选择策略模型根据前3小时的策略优化参数结果开始更新（end_date日期为当前日期-6天）
### 前0小时，交易数据更新，策略优化参数更新，选择策略模型根据前1小时的策略优化参数结果开始更新（end_date日期为当前日期-6天），交易策略根据前1小时的选择策略模型上线。
### 后1小时，选择策略模型根据前0小时的策略优化参数结果开始更新（end_date日期为当前日期-6天），交易策略根据前0小时的选择策略模型上线。
### 后2小时，交易策略根据前1小时的选择策略模型上线。
### 第6天，根据前0小时策略优化参数已经更新到apply6，因此可以调用（end_date日期为当前日期-6天）的选择策略模型来查看是否需要继续持续这个交易策略3天。

# 实盘阶段
/home/WLH_trade/0615/trading/trading_box/run_margin_tradebot.sh

# 数据库资料：
## 1，无外部信息，加入norm和L2正则化
    cur_study_name = f'ModelSelect-study-2023-10-23_norm_{rolling_len}-{date}-lambda_1{lambda_1}'
    old_study_name = f'ModelSelect-study-2023-10-23_norm_{rolling_len}-{old_date}-lambda_1{lambda_1}'
    db_name = f"rolling_select_strategy_model-2023-10-23_norm_{rolling_len}-lambda_1{lambda_1}.db"
## 2，无外部信息，加入L2正则化
    cur_study_name = f'ModelSelect-study-2023-10-19_norm_{rolling_len}-{date}-lambda_1{lambda_1}'
    old_study_name = f'ModelSelect-study-2023-10-19_norm_{rolling_len}-{old_date}-lambda_1{lambda_1}'
    db_name = f"rolling_select_strategy_model-2023-10-19_{rolling_len}-lambda_1{lambda_1}.db"
## 3, 有外部信息：PCA，比特币价格涨跌幅，比特币价格涨跌幅波动率，比特币交易金额涨跌幅，比特币交易金额涨跌幅波动率。加入norm和L2正则化。外部信息是带入L2正则化一起优化。外部信息的lambda目前设置为和L2正则化一样。
    cur_study_name = f'ModelSelect-study-2023-10-28_norm_{rolling_len}-{date}-lambda_1{lambda_1}_PCA'
    old_study_name = f'ModelSelect-study-2023-10-28_norm_{rolling_len}-{old_date}-lambda_1{lambda_1}_PCA'
    db_name = f"rolling_select_strategy_model-2023-10-28_norm_{rolling_len}-lambda_1{lambda_1}_PCA.db"
## 4，新版有外部信息：PCA，比特币价格涨跌幅，比特币价格涨跌幅波动率，比特币交易金额涨跌幅，比特币交易金额涨跌幅波动率。加入norm和L2正则化。外部信息是带入L2正则化一起优化。外部信息的lambda目前设置为和L2正则化一样。
    cur_study_name = f'ModelSelect-study-2023-12-10_norm_{rolling_len}-{date}-lambda_1{lambda_1}'
    old_study_name = f'ModelSelect-study-2023-12-10_norm_{rolling_len}-{old_date}-lambda_1{lambda_1}'
    db_name = f"rolling_select_strategy_model-2023-12-10_norm_{rolling_len}-lambda_1{lambda_1}.db"
    lambda_1s=(0 0.1 0.15 0.2 0.3)
