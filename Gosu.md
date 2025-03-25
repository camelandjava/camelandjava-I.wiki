var policy = entity.Policy.finder.findPolicyByPolicyNumber("8121245958302")
var currentDate = DateUtil.currentDate()

var categorizedPeriods = policy.BoundPeriods
  .where(\period -> period.MostRecentModel) // Filter for most recent models
  .map(\period -> {
    var category = 
      if (currentDate < period.PeriodStart) "scheduledOrNIF" 
      else if (currentDate >= period.PeriodStart and currentDate < period.PeriodEnd) "current"
      else if (currentDate > period.PeriodEnd) "prior"
      else null // Handle unexpected cases
    return { "period": period, "category": category }
  })
  .where(\item -> item.category != null) // Remove items without a category
  .orderByDescending(\item -> item.period.CreateTime)
  .groupBy(\item -> item.category) // Group by category
