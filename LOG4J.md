```
log4j.rootLogger=INFO,console,all

log4j.appender.console=org.apache.log4j.ConsoleAppender
log4j.appender.console.layout=org.apache.log4j.PatternLayout
log4j.appender.console.layout.ConversionPattern=[SHOP] %d{yyyy-MM-dd HH:mm:ss} [%5p] (%F:%L) - %m%n
log4j.logger.freemarker=FATAL

log4j.appender.all = org.apache.log4j.DailyRollingFileAppender
log4j.appender.all.File = ${catalina.home}/logs/st.log
log4j.appender.all.layout=org.apache.log4j.PatternLayout
log4j.appender.all.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.ProducerAddBorrow=INFO,ProducerAddBorrow
log4j.additivity.ProducerAddBorrow = false
log4j.appender.ProducerAddBorrow=org.apache.log4j.DailyRollingFileAppender
log4j.appender.ProducerAddBorrow.File=${catalina.home}/logs/autoaddborrow.log
log4j.appender.ProducerAddBorrow.layout=org.apache.log4j.PatternLayout
log4j.appender.ProducerAddBorrow.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.ProducerAutoRecall=INFO,ProducerAutoRecall
log4j.additivity.ProducerAutoRecall = false
log4j.appender.ProducerAutoRecall=org.apache.log4j.DailyRollingFileAppender
log4j.appender.ProducerAutoRecall.File=${catalina.home}/logs/autorecall.log
log4j.appender.ProducerAutoRecall.layout=org.apache.log4j.PatternLayout
log4j.appender.ProducerAutoRecall.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.AutoRecallDeductTenderFreeze=INFO,AutoRecallDeductTenderFreeze
log4j.additivity.AutoRecallDeductTenderFreeze = false
log4j.appender.AutoRecallDeductTenderFreeze=org.apache.log4j.DailyRollingFileAppender
log4j.appender.AutoRecallDeductTenderFreeze.File=${catalina.home}/logs/autoRecallDeductTenderFreeze.log
log4j.appender.AutoRecallDeductTenderFreeze.layout=org.apache.log4j.PatternLayout
log4j.appender.AutoRecallDeductTenderFreeze.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.ProducerDestroyCoupon=INFO,ProducerDestroyCoupon
log4j.additivity.ProducerDestroyCoupon = false
log4j.appender.ProducerDestroyCoupon=org.apache.log4j.DailyRollingFileAppender
log4j.appender.ProducerDestroyCoupon.File=${catalina.home}/logs/destroycoupon.log
log4j.appender.ProducerDestroyCoupon.layout=org.apache.log4j.PatternLayout
log4j.appender.ProducerDestroyCoupon.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.ProducerFlowRepay=INFO,ProducerFlowRepay
log4j.additivity.ProducerFlowRepay = false
log4j.appender.ProducerFlowRepay=org.apache.log4j.DailyRollingFileAppender
log4j.appender.ProducerFlowRepay.File=${catalina.home}/logs/flowrepay.log
log4j.appender.ProducerFlowRepay.layout=org.apache.log4j.PatternLayout
log4j.appender.ProducerFlowRepay.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.ProducerFullFail=INFO,ProducerFullFail
log4j.additivity.ProducerFullFail = false
log4j.appender.ProducerFullFail=org.apache.log4j.DailyRollingFileAppender
log4j.appender.ProducerFullFail.File=${catalina.home}/logs/fullfail.log
log4j.appender.ProducerFullFail.layout=org.apache.log4j.PatternLayout
log4j.appender.ProducerFullFail.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.ProducerFullSuccess=INFO,ProducerFullSuccess
log4j.additivity.ProducerFullSuccess = false
log4j.appender.ProducerFullSuccess=org.apache.log4j.DailyRollingFileAppender
log4j.appender.ProducerFullSuccess.File=${catalina.home}/logs/fullsuccess.log
log4j.appender.ProducerFullSuccess.layout=org.apache.log4j.PatternLayout
log4j.appender.ProducerFullSuccess.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.ProducerRepay=INFO,ProducerRepay
log4j.additivity.ProducerRepay = false
log4j.appender.ProducerRepay=org.apache.log4j.DailyRollingFileAppender
log4j.appender.ProducerRepay.File=${catalina.home}/logs/repay.log
log4j.appender.ProducerRepay.layout=org.apache.log4j.PatternLayout
log4j.appender.ProducerRepay.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.ProducerRepayCollection=INFO,ProducerRepayCollection
log4j.additivity.ProducerRepayCollection = false
log4j.appender.ProducerRepayCollection=org.apache.log4j.DailyRollingFileAppender
log4j.appender.ProducerRepayCollection.File=${catalina.home}/logs/repaycollection.log
log4j.appender.ProducerRepayCollection.layout=org.apache.log4j.PatternLayout
log4j.appender.ProducerRepayCollection.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.ProducerUpdateExpireUser=INFO,ProducerUpdateExpireUser
log4j.additivity.ProducerUpdateExpireUser = false
log4j.appender.ProducerUpdateExpireUser=org.apache.log4j.DailyRollingFileAppender
log4j.appender.ProducerUpdateExpireUser.File=${catalina.home}/logs/updateexpireUser.log
log4j.appender.ProducerUpdateExpireUser.layout=org.apache.log4j.PatternLayout
log4j.appender.ProducerUpdateExpireUser.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.ProducerAutoTender=INFO,ProducerAutoTender
log4j.additivity.ProducerAutoTender = false
log4j.appender.ProducerAutoTender=org.apache.log4j.DailyRollingFileAppender
log4j.appender.ProducerAutoTender.File=${catalina.home}/logs/autoTender.log
log4j.appender.ProducerAutoTender.layout=org.apache.log4j.PatternLayout
log4j.appender.ProducerAutoTender.layout.ConversionPattern=%d %p [%c] - %m%n


log4j.logger.ProducerUserAwardReady=INFO,ProducerUserAwardReady
log4j.additivity.ProducerUserAwardReady = false
log4j.appender.ProducerUserAwardReady=org.apache.log4j.DailyRollingFileAppender
log4j.appender.ProducerUserAwardReady.File=${catalina.home}/logs/userawardready.log
log4j.appender.ProducerUserAwardReady.layout=org.apache.log4j.PatternLayout
log4j.appender.ProducerUserAwardReady.layout.ConversionPattern=%d %p [%c] - %m%n


log4j.logger.CalcLateInterest=INFO,CalcLateInterest
log4j.additivity.CalcLateInterest = false
log4j.appender.CalcLateInterest=org.apache.log4j.DailyRollingFileAppender
log4j.appender.CalcLateInterest.File=${catalina.home}/logs/calcLateinterest.log
log4j.appender.CalcLateInterest.layout=org.apache.log4j.PatternLayout
log4j.appender.CalcLateInterest.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.NoticeBorrowerRepay=INFO,NoticeBorrowerRepay
log4j.additivity.NoticeBorrowerRepay = false
log4j.appender.NoticeBorrowerRepay=org.apache.log4j.DailyRollingFileAppender
log4j.appender.NoticeBorrowerRepay.File=${catalina.home}/logs/noticeborrowerrepay.log
log4j.appender.NoticeBorrowerRepay.layout=org.apache.log4j.PatternLayout
log4j.appender.NoticeBorrowerRepay.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.SendMsgToVIPUser=INFO,SendMsgToVIPUser
log4j.additivity.SendMsgToVIPUser = false
log4j.appender.SendMsgToVIPUser=org.apache.log4j.DailyRollingFileAppender
log4j.appender.SendMsgToVIPUser.File=${catalina.home}/logs/sendMsgtoVIPUser.log
log4j.appender.SendMsgToVIPUser.layout=org.apache.log4j.PatternLayout
log4j.appender.SendMsgToVIPUser.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.UpdateCreditLevel=INFO,UpdateCreditLevel
log4j.additivity.UpdateCreditLevel = false
log4j.appender.UpdateCreditLevel=org.apache.log4j.DailyRollingFileAppender
log4j.appender.UpdateCreditLevel.File=${catalina.home}/logs/updateCreditLevel.log
log4j.appender.UpdateCreditLevel.layout=org.apache.log4j.PatternLayout
log4j.appender.UpdateCreditLevel.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.UpdateOutdateRecharge=INFO,UpdateOutdateRecharge
log4j.additivity.UpdateOutdateRecharge = false
log4j.appender.UpdateOutdateRecharge=org.apache.log4j.DailyRollingFileAppender
log4j.appender.UpdateOutdateRecharge.File=${catalina.home}/logs/updateoutdaterecharge.log
log4j.appender.UpdateOutdateRecharge.layout=org.apache.log4j.PatternLayout
log4j.appender.UpdateOutdateRecharge.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.CalcTodayTenderSummary=INFO,CalcTodayTenderSummary
log4j.additivity.CalcTodayTenderSummary = false
log4j.appender.CalcTodayTenderSummary=org.apache.log4j.DailyRollingFileAppender
log4j.appender.CalcTodayTenderSummary.File=${catalina.home}/logs/calctodaytendersummary.log
log4j.appender.CalcTodayTenderSummary.layout=org.apache.log4j.PatternLayout
log4j.appender.CalcTodayTenderSummary.layout.ConversionPattern=%d %p [%c] - %m%n


log4j.logger.ProducerRepayNotice=INFO,ProducerRepayNotice
log4j.additivity.ProducerRepayNotice = false
log4j.appender.ProducerRepayNotice=org.apache.log4j.DailyRollingFileAppender
log4j.appender.ProducerRepayNotice.File=${catalina.home}/logs/sendRepayNotice.log
log4j.appender.ProducerRepayNotice.layout=org.apache.log4j.PatternLayout
log4j.appender.ProducerRepayNotice.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.SendMsgToQuanUser=INFO,SendMsgToQuanUser
log4j.additivity.SendMsgToQuanUser = false
log4j.appender.SendMsgToQuanUser=org.apache.log4j.DailyRollingFileAppender
log4j.appender.SendMsgToQuanUser.File=${catalina.home}/logs/SendMsgToQuanUser.log
log4j.appender.SendMsgToQuanUser.layout=org.apache.log4j.PatternLayout
log4j.appender.SendMsgToQuanUser.layout.ConversionPattern=%d %p [%c] - %m%n

##\u4f9b\u5e94\u94fe\u8d37\u81ea\u52a8\u6295\u6807\u65e5\u5fd7
log4j.logger.supplyChainAddBorrow=INFO,supplyChainAddBorrow
log4j.additivity.supplyChainAddBorrow = false
log4j.appender.supplyChainAddBorrow=org.apache.log4j.DailyRollingFileAppender
log4j.appender.supplyChainAddBorrow.File=${catalina.home}/logs/supplyChainAddBorrow.log
log4j.appender.supplyChainAddBorrow.layout=org.apache.log4j.PatternLayout
log4j.appender.supplyChainAddBorrow.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.ProducerLoanVerifyFailDeductTenderFreeze=INFO,ProducerLoanVerifyFailDeductTenderFreeze
log4j.additivity.ProducerLoanVerifyFailDeductTenderFreeze = false
log4j.appender.ProducerLoanVerifyFailDeductTenderFreeze=org.apache.log4j.DailyRollingFileAppender
log4j.appender.ProducerLoanVerifyFailDeductTenderFreeze.File=${catalina.home}/logs/loanVerifyFailDeductTenderFreeze.log
log4j.appender.ProducerLoanVerifyFailDeductTenderFreeze.layout=org.apache.log4j.PatternLayout
log4j.appender.ProducerLoanVerifyFailDeductTenderFreeze.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.ProducerLoanVerifyFail=INFO,ProducerLoanVerifyFail
log4j.additivity.ProducerLoanVerifyFail = false
log4j.appender.ProducerLoanVerifyFail=org.apache.log4j.DailyRollingFileAppender
log4j.appender.ProducerLoanVerifyFail.File=${catalina.home}/logs/loanVerifyFail.log
log4j.appender.ProducerLoanVerifyFail.layout=org.apache.log4j.PatternLayout
log4j.appender.ProducerLoanVerifyFail.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.ProducerRepayCollectionAdvanced=INFO,ProducerRepayCollectionAdvanced
log4j.additivity.ProducerRepayCollectionAdvanced = false
log4j.appender.ProducerRepayCollectionAdvanced=org.apache.log4j.DailyRollingFileAppender
log4j.appender.ProducerRepayCollectionAdvanced.File=${catalina.home}/logs/repayCollectionAdvanced.log
log4j.appender.ProducerRepayCollectionAdvanced.layout=org.apache.log4j.PatternLayout
log4j.appender.ProducerRepayCollectionAdvanced.layout.ConversionPattern=%d %p [%c] - %m%n

log4j.logger.ProducerExpiredCoupon=INFO,ProducerExpiredCoupon
log4j.additivity.ProducerExpiredCoupon = false
log4j.appender.ProducerExpiredCoupon=org.apache.log4j.DailyRollingFileAppender
log4j.appender.ProducerExpiredCoupon.File=${catalina.home}/logs/expiredCoupon.log
log4j.appender.ProducerExpiredCoupon.layout=org.apache.log4j.PatternLayout
log4j.appender.ProducerExpiredCoupon.layout.ConversionPattern=%d %p [%c] - %m%n

```