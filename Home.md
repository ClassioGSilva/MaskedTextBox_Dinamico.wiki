        txtDocumento.Clear()
        If cmbTipoPessoa.Text = "Juridica" Then
            txtDocumento.Mask = "99,999,999/9999-99"
        Else
            txtDocumento.Mask = "999,999,999-99"
            End If