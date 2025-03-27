Function SampleSize(ConfidenceLevel As Double, MarginOfError As Double, _
                   PopulationProportion As Double, IsFinite As Boolean, _
                   PopulationSize As Double) As Variant
    ' Input validation
    If ConfidenceLevel <> 90 And ConfidenceLevel <> 95 And ConfidenceLevel <> 99 Then
        SampleSize = CVErr(xlErrValue)
        Exit Function
    End If
    
    If MarginOfError < 1 Or MarginOfError > 20 Then
        SampleSize = CVErr(xlErrValue)
        Exit Function
    End If
    
    If PopulationProportion < 0 Or PopulationProportion > 100 Then
        SampleSize = CVErr(xlErrValue)
        Exit Function
    End If
    
    If IsFinite And PopulationSize <= 0 Then
        SampleSize = CVErr(xlErrValue)
        Exit Function
    End If
    
    ' Get z-score based on confidence level
    Dim zScore As Double
    Select Case ConfidenceLevel
        Case 90
            zScore = 1.645
        Case 95
            zScore = 1.96
        Case 99
            zScore = 2.576
    End Select
    
    ' Convert percentages to decimals
    Dim moe As Double
    moe = MarginOfError / 100
    
    Dim p As Double
    p = PopulationProportion / 100
    
    Dim q As Double
    q = 1 - p
    
    ' Calculate initial sample size (infinite population)
    Dim sampleSize As Double
    sampleSize = (zScore * zScore * p * q) / (moe * moe)
    
    ' Adjust for finite population if applicable
    If IsFinite Then
        sampleSize = (sampleSize * PopulationSize) / (sampleSize + PopulationSize - 1)
    End If
    
    ' Return rounded up value
    SampleSize = Application.WorksheetFunction.RoundUp(sampleSize, 0)
End Function